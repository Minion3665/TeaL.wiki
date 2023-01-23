Over the development of TeaL, there were often points where I had to decide on implementation details. Overall, I attempted to choose the best solution for TeaL which is not always the one that required the most skill to implement. 

As an example, I decided to use Rust's excellent builtin sorting algorithms in the final program rather than writing my own as theirs are better optimized and using a standard solution also increases readability. Despite this, I wrote code for sorting, searching etc. which is documented here.

## Sorting algorithms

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
