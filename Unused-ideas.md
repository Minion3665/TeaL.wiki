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

fn merge<T, F>(comparison: F, first: Vec<T>, second: Vec<T>) -> Vec<T> 
    where F: Fn(T, T) -> i64 {
        let mut sorted: Vec<T> = Vec::new();

        let mut first = VecDeque::from(first);
        let mut second = VecDeque::from(second);

        while first.len() > 0 && second.len() > 0 {
            if comparison(first[0], second[0]) >= 0 {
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
    where F: Fn(T, T) -> i64 {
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
                .map(|xs| if xs.len() == 1 { xs[0] } else { merge(comparison, xs[0], xs[1]) })
                .collect();
            // Merge down until we only have 1 list left
        }

        lists[0]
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