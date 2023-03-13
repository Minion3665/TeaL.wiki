Over the development of TeaL, there were often points where I had to decide on implementation details. Overall, I attempted to choose the best solution for TeaL which is not always the one that required the most skill to implement. 

As an example, I decided to use Rust's excellent builtin sorting algorithms in the final program rather than writing my own as theirs are better optimized and using a standard solution also increases readability. Despite this, I wrote code for sorting, searching etc. which is documented here.

## Sorting algorithms

### What is used

In my final project, I used Rust's `sort_by_key` method. For example the search function at time of writing is like so:

```rust
pub fn search(term: &str, tasks: Vec<Task>) -> Vec<Task> {
    let matcher = SkimMatcherV2::default();

    let mut scored_tasks = tasks.into_iter()
        .filter_map(|task| matcher.fuzzy_match(&task.description, term).map(|score| (task, score)))
        .collect::<Vec<(Task, i64)>>();

    scored_tasks.sort_by_key(|scored_task| scored_task.1);

    scored_tasks.into_iter().map(|scored_task| scored_task.0).collect()
}
```

This function uses `SkimMatcherV2` from the `fuzzy_matcher` crate to assign scores to each matching task, and then sorts by the scores. In particular the line

```rust
scored_tasks.sort_by_key(|scored_task| scored_task.1);
```

uses the `sort_by_key` method to sort by the second item in the scored_task tuple (the score)

### Alternative implementations

The following were alternative implementations considered for this function, along with the code needed to make them run

#### A custom merge sort method

We could implement merge sort like this:

```rust
use std::collections::VecDeque;

fn merge<T, F>(comparison: &F, first: Vec<T>, second: Vec<T>) -> Vec<T> 
    where F: Fn(T, T) -> i64, T: Clone {
        let mut sorted: Vec<T> = Vec::new();

        let mut first = VecDeque::from(first);
        let mut second = VecDeque::from(second);

        while first.len() > 0 && second.len() > 0 {
            if comparison(first[0].clone(), second[0].clone()) >= 0 {
                sorted.push(first.pop_front().unwrap());
            } else {
                sorted.push(second.pop_front().unwrap());
            }
        }

        sorted.append(&mut Vec::from(first));
        sorted.append(&mut Vec::from(second));

        sorted
}

pub fn merge_sort<T, F>(list: Vec<T>, comparison: F) -> Vec<T>
    where F: Fn(T, T) -> i64, T: Clone {
        if list.len() < 2 {
            // If there isn't anything to sort, don't
            return list
        }

        let mut lists: Vec<Vec<T>> = list
            .into_iter()
            .map(|x| vec![x])
            .collect();
        // Split the list up into length 1 lists
        
        while lists.len() > 1 {
            lists = lists
                .chunks(2)
                .into_iter()
                .map(&|xs: &[Vec<T>]| if xs.len() == 1 { xs[0].clone() } else { merge(&comparison, xs[0].clone(), xs[1].clone()) })
                .collect();
            // Merge down until we only have 1 list left
        }

        lists[0].clone()
        // Return the remaining list
}
```

Which would be used in the search function like this:

```rust
pub fn search(term: &str, tasks: Vec<Task>) -> Vec<Task> {
    let matcher = SkimMatcherV2::default();

    let mut scored_tasks = tasks.into_iter()
        .filter_map(|task| matcher.fuzzy_match(&task.description, term).map(|score| (task, score)))
        .collect::<Vec<(Task, i64)>>();

    scored_tasks = merge_sort(scored_tasks, |task1, task2| task1.1 - task2.1);

    scored_tasks.into_iter().map(|scored_task| scored_task.0).collect()
}
```

This is less efficient than the Rust default sorting algorithm (which is based on merge sort but better optimized), and relies on, for example, converting between Vec and VecDeque (in order to use `pop_front`). Because of this, using Rust's builtin method is better here

(see also [StackOverflow: "What sorting algorithm does Rust's built-in `sort` use?"](https://stackoverflow.com/questions/54852554/what-sorting-algorithm-does-rusts-built-in-sort-use), [Rust's "sort" source code](https://github.com/rust-lang/rust/blob/5f60208ba11171c249284f8fe0ea6b3e9b63383c/src/liballoc/slice.rs#L841-L980), [Rust's "sort" documentation](https://doc.rust-lang.org/std/primitive.slice.html#method.sort))

#### Using sort in SQL

SQL can sort too, the query I currently use to fetch all my tasks from the database looks like this

```rust
    pub async fn list_tasks(&mut self) -> Result<Vec<Task>, Error> {
        sqlx::query_as!(Task, "SELECT * FROM tasks")
            .fetch_all(&mut self.connection)
            .await
    }
```

with the actual SQL run being only

```sql
SELECT * FROM tasks
```

Were it desirable, I could sort here instead. For example, to sort by the task ID I could run

```sql
SELECT * FROM tasks ORDER BY id
```

I rejected this as an idea for uniformity and flexibility. It is possible sorting in-sql would be more efficient as it could allow use of an index

2> When doing an indexed lookup of a row, the usual procedure is to do a binary search on the index to find the index entry, then extract the [rowid](https://www.sqlite.org/lang_createtable.html#rowid) from the index and use that [rowid](https://www.sqlite.org/lang_createtable.html#rowid) to do a binary search on the original table. Thus a typical indexed lookup involves two binary searches. If, however, all columns that were to be fetched from the table are already available in the index itself, SQLite will use the values contained in the index and will never look up the original table row. This saves one binary search for each row and **can make many queries run twice as fast**.
> When an index contains all of the data needed for a query and when the original table never needs to be consulted, we call that index a "covering index".
> **SQLite attempts to use an index to satisfy the ORDER BY clause of a query when possible**. When faced with the choice of using an index to satisfy WHERE clause constraints or satisfying an ORDER BY clause, SQLite does the same cost analysis described above and **chooses the index that it believes will result in the fastest answer**.
- [SQLite's page on optimizations](https://www.sqlite.org/optoverview.html"), headings 9 and 10, emphasis mine

however use of this would limit my ability to sort by conditions not contained in my database greatly. The prior example of searching works well here: SQLite does not implement a fuzzy searching algorithm so it would be impossible for me to use this sorting method for all cases. Additionally it would be a challenge for me to both use SQL-native sorting and retain [the checked nature of all database queries](https://github.com/Minion3665/TeaL/wiki/SQL)

As an example, both naïve approaches simply do not compile

```rust
    pub async fn list_tasks(&mut self, column: &str) -> Result<Vec<Task>, Error> {
        sqlx::query_as!(Task, "SELECT * FROM tasks ORDER BY ?", column)
            .fetch_all(&mut self.connection)
            .await
    }
```

```
    pub async fn list_tasks(&mut self, column: &str) -> Result<Vec<Task>, Error> {
        sqlx::query_as!(Task, format("SELECT * FROM tasks ORDER BY {column}"))
            .fetch_all(&mut self.connection)
            .await
    }
```

Rust cannot guarantee that this query will not fail at runtime, as it doesn't know that we will always pass in a valid column. Because of this, I'd to do something like this

```rust
    pub async fn list_tasks(&mut self) -> Result<Vec<Task>, Error> {
        self.list_tasks_sorted("id").await
    }
    pub async fn list_tasks_sorted(&mut self, column: &str) -> Result<Vec<Task>, Error> {
        sqlx::query_as(format!("SELECT * FROM tasks ORDER BY {column}").as_str())
            .fetch_all(&mut self.connection)
            .await
    }
```

as well as deriving my task struct from `sqlx::FromRow`

```rust
#[derive(Debug,Clone,sqlx::FromRow)]
pub struct Task {
    pub id: i64, // IMPORTANT: This begins from 1, *not* 0
    pub description: String,
    pub complete: bool
}
```

Notice that `sqlx::query_as` no longer has an `!` after it. This means that it is no longer checked against my development database at compile time, introducing the possibility of runtime errors.

## Searching through tasks

Careful consideration was also given to using [the `fuzzy_matcher` crate](https://github.com/lotabout/fuzzy-matcher) for searching

```rust
use fuzzy_matcher::{FuzzyMatcher, skim::SkimMatcherV2};

pub fn search(term: &str, tasks: Vec<Task>) -> Vec<Task> {
    let matcher = SkimMatcherV2::default();

    let mut scored_tasks = tasks.into_iter()
        .filter_map(|task| matcher.fuzzy_match(&task.description, term).map(|score| (task, score)))
        .collect::<Vec<(Task, i64)>>();

    scored_tasks.sort_by_key(|scored_task| scored_task.1);

    scored_tasks.into_iter().map(|scored_task| scored_task.0).collect()
}
```

Fuzzy matcher is efficient: [it uses a modified version of the Smith-Waterman algorithm](https://github.com/lotabout/fuzzy-matcher#skim-v2) to have `O(mn)` time and space complexity so for short search strings it does not many operations even with large task lists. It provides a "score" of how close tasks are giving me a quick and easy way to sort by the best. It was considered better to use this already established and stable algorithm and crate for fuzzy searching rather than implement my own solution.

### Alternative implementations

#### A custom search score implementation
One way to score tasks would be through [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance), a method of seeing how far apart two strings are by how many edits would need to be made to get from one to the other. Wikipedia gives a trivial implementation image here reproduced:
![[Pasted image 20230308121817.png]]
As you can see, this is not particularly difficult to implement - here's my implementation in rust.
```rust
pub fn levenshtein(a: &str, b: &str) -> usize {
	if a.len() == 0 {
		return b.len();
	}
	if b.len() == 0 {
		return a.len();
	}
	let mut a_iter = a.chars();
	let mut b_iter = b.chars();

	let a_head = a_iter.next();
	let b_head = b_iter.next();
	let a_tail: &str = &a_iter.collect::<String>();
	let b_tail: &str = &b_iter.collect::<String>();

	if a_head == b_head {
		return levenshtein(a_tail, b_tail);
	}
	
	1 + [
		levenshtein(a_tail, b),
		levenshtein(a, b_tail),
		levenshtein(a_tail, b_tail),
	].iter().min().unwrap()
}
```
This is implemented with an identical algorithm to the Wikipedia image above, although we do need to use iterators in order to get the head and tail of the word.

I put this into a file with a small main function as a test before putting it into my project:
```rust
pub fn main() {
  println!("Distance Skyler <-> Grey: {}", levenshtein("Skyler", "Grey"));
  println!("Distance TeaL <-> Task List: {}", levenshtein("TeaL", "Task List"));
  println!("Distance NEA <-> Grade A*: {}", levenshtein("NEA", "Grade A*"));
}
```
```bash
$ rustc -o main main.rs
$ ./main
Distance Skyler <-> Grey: 5
Distance TeaL <-> Task List: 7
Distance NEA <-> Grade A*: 7
```
As you can see, it works! This is exactly what we'd expect... except it's really, really slow. As the number of tasks scales up, you need to run the score function once per task. Each call of the levenshtein distance function has the potential to call 3 more instances of itself. It might be possible to use [Levenshtein automaton](https://en.wikipedia.org/wiki/Levenshtein_automaton) to fix this problem, however it would still penalize short search strings unnecessarily as a shorter string needs more characters added to get to the final result. Because of these problems I asked my client which they would prefer and they decided I should focus on adding other features rather than spending time on a poorer search algorithm than I could get from a library.


(see also: [Wikipedia: "Smith-Waterman algorithm"](https://en.wikipedia.org/wiki/Smith%E2%80%93Waterman_algorithm))