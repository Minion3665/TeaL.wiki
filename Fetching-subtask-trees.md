I've previously written about both [how TeaL draws subtask trees](Box-drawing) and [how TeaL uses and ensures the validity of SQL](SQL), but neither of those mention the complexity of the SQL we need to use to get the data we need or how we convert that returned data into a tree.

Let's task a little about database design...

### The basics of relational data
This is a relation:
;![[Pasted image 20230220153453.png]]
A parent has an ID, and each child has a field which refers to the ID of the parent. When you want to fetch the children along with the parent, you might do something like this...
```sql
SELECT Parent.Name, Child.* FROM Child INNER JOIN Parent ON Child.ParentPrimaryKey = Parent.ParentPrimaryKey WHERE Parent.ParentPrimaryKey == 3
```

### The task table
At the current time of writing, this is what the task table looks like:
![[Pasted image 20230220153731.png]]
Oh... it looks like *the task table refers to itself, so tasks in the table can have other tasks as parents*. Well that's alright... we'll need to alias the table, so the names don't collide, but I'm sure that's fine...
```sql
SELECT Parent.*, Child.* FROM tasks Child INNER JOIN tasks Parent ON Child.parent = Parent.id WHERE Parent.id == 3
```
Well, that wasn't so bad, was it? Except... what if our children have children? Well, we *could* do something like this...
```sql
BEGIN EXCLUSIVE; -- avoid data races

SELECT Parent.*, Child.* FROM tasks Child INNER JOIN tasks Parent ON Child.parent = Parent.id WHERE Parent.id == 3
-- Do something here to repeat this statement for all the children

COMMIT;
```
...but that would get messy very quickly and require querying the database a lot if there's a large tree. It'd be far nicer if there was something in SQLite to help us!

### Something in SQLite to help us
Luckily, SQLite has a statement to help us make recursive fetches from the database:
```sql
WITH RECURSIVE subtask_tree AS (
		SELECT *
		FROM tasks
		WHERE id = ?
	UNION
		SELECT subtasks.*
		FROM tasks subtasks
	INNER JOIN subtask_tree ON subtask_tree.id = subtasks.parent
)
SELECT * FROM subtask_tree
```
Let's break this down, shall we?

```sql
WITH RECURSIVE subtask_tree AS
```
"I'm defining a recursive tree, which you should call subtask_tree for the rest of the statement"

```sql
		SELECT *
		FROM tasks
		WHERE id = ?
```
"Select my root task by its ID[^1]"

```sql
	UNION
```
"do this query alongside another query and give me the results for both of them"

```sql
		SELECT subtasks.*
		FROM tasks subtasks
```
"select all the tasks, call the table subtasks so that I don't mix it with the tasks from before"

```sql
	INNER JOIN subtask_tree ON subtask_tree.id = subtasks.parent
```
"get the child tasks of the subtree task" (remember we're running this recursively, so this will be run for those child tasks too, and the children of the children, etc.)

```sql
SELECT * FROM subtask_tree
```
"finally, select all the tasks in our tree"

*Phew, so we're done, right? Well, maybe...*

### Constructing the tree
Let's run the query in an SQLite shell:
```sql
sqlite> .mode table
sqlite> .headers on
sqlite> WITH RECURSIVE subtask_tree AS (
		SELECT *
		FROM tasks
		WHERE id = 1
	UNION
		SELECT subtasks.*
		FROM tasks subtasks
	INNER JOIN subtask_tree ON subtask_tree.id = subtasks.parent
)
SELECT * FROM subtask_tree;
+----+-------------+----------+--------+
| id | description | complete | parent |
+----+-------------+----------+--------+
| 1  | Level 1     | 0        |        |
| 2  | Level 2     | 0        | 1      |
| 3  | Level 3     | 0        | 2      |
| 4  | Level 4     | 0        | 3      |
| 15 | Level 4.2   | 0        | 3      |
| 16 | Level 4.3   | 0        | 3      |
| 5  | Level 5     | 0        | 4      |
| 13 | Level 5.2   | 0        | 4      |
| 14 | Level 5.3   | 0        | 4      |
| 6  | Level 6     | 0        | 5      |
| 7  | Level 7     | 0        | 6      |
| 8  | Level 8     | 0        | 7      |
| 9  | Level 9     | 0        | 8      |
| 10 | Level 10    | 0        | 9      |
| 11 | Level 11    | 0        | 10     |
| 12 | Level 12    | 0        | 11     |
+----+-------------+----------+--------+
```
Well... it returned the right tasks. I suppose that's good
Let's try again with task 4...
```sql
sqlite> WITH RECURSIVE subtask_tree AS (
		SELECT *
		FROM tasks
		WHERE id = 4
	UNION
		SELECT subtasks.*
		FROM tasks subtasks
	INNER JOIN subtask_tree ON subtask_tree.id = subtasks.parent
)
SELECT * FROM subtask_tree;
+----+-------------+----------+--------+
| id | description | complete | parent |
+----+-------------+----------+--------+
| 4  | Level 4     | 0        | 3      |
| 5  | Level 5     | 0        | 4      |
| 13 | Level 5.2   | 0        | 4      |
| 14 | Level 5.3   | 0        | 4      |
| 6  | Level 6     | 0        | 5      |
| 7  | Level 7     | 0        | 6      |
| 8  | Level 8     | 0        | 7      |
| 9  | Level 9     | 0        | 8      |
| 10 | Level 10    | 0        | 9      |
| 11 | Level 11    | 0        | 10     |
| 12 | Level 12    | 0        | 11     |
+----+-------------+----------+--------+
sqlite> 
```
Again, the right tasks, but how do we use this? If I'm on task 4 and want to get its children, that's still a search for tasks... it's better but not great.

In rust, this result is represented like so:
```rust
pub struct Task {
    pub id: i64,
    pub description: String,
    pub complete: bool,
    pub parent: Option<i64>,
}
```
```rust
Vec<Task>
```
It's the same problem, if we have a `Task` how do we get its children? It'd be nicer to have something like this...
```rust
pub struct TaskTree {
    pub id: i64,
    pub description: String,
    pub complete: bool,
    pub children: Vec<TaskTree>,
    pub level: usize,
}
```

Well, as you may have guessed, we do convert our `Vec<Task>` to a `TaskTree`! Let's explore how it works...

> `// Some code has been rearranged and reordered below this comment. It still runs identically to the code in my project`
```rust
struct TaskAndChildMap<'a, 'b> {
    task: &'a Task,
    child_map: &'b HashMap<i64, Vec<Task>>,
    level: usize,
}
struct TaskAndChildTrees<'a> {
    task: &'a Task,
    children: Vec<TaskTree>,
    level: usize
}
```
We'll need a few different data formats for our conversion functions to take. I'll define these as structs...

```rust
impl<'a> From<TaskAndChildTrees<'a>> for TaskTree {
    fn from(task_and_tree: TaskAndChildTrees<'a>) -> Self {
        TaskTree {
            id: task_and_tree.task.id,
            description: task_and_tree.task.description.clone(),
            complete: task_and_tree.task.complete,
            children: task_and_tree.children,
            level: task_and_tree.level,
        }
    }
}
```
Let's assume that we have a task and all the branches that need to go under it in the tree. In that case, we can take the data from the task and just... add it to the tree, supplying the children to fill the children field.

Now how about if we have a task as well as a map of parents to tasks. Here's what that might look like:[^2]
```rust
TaskAndChildMap {
	task: Task0,
	child_map: hashmap!{
	    0 => vec![Task1, Task2],
	    1 => vec![Task3],
	    2 => vec![Task4],
	},
	level: 0,
};
```

[^2]: This snippet uses maplit, a rust crate which provides a hashmap macro. It isn't used in my NEA, but [rust has no construct to represent a literal hashmap](https://stackoverflow.com/a/44419826/12293760)

Firstly, it's important to recognize that we don't need to convert all the way to a `TaskTree`, it is enough to convert to a `TaskAndChildTrees` because we already know how to convert that to a `TaskTree`.

With that in mind:
```rust
impl<'a, 'b> From<TaskAndChildMap<'a, 'b>> for TaskTree {
    fn from(
        task_and_child_map: TaskAndChildMap<'a, 'b>,
    ) -> Self {
        TaskAndChildTrees {
            task: task_and_child_map.task,
            children: task_and_child_map.child_map
                .get(&task_and_child_map.task.id)
                .unwrap_or(&Vec::<Task>::default())
                .into_iter()
                .map(|task| TaskAndChildMap {
                    task: task, 
                    child_map: &task_and_child_map.child_map,
                    level: task_and_child_map.level + 1
                }.into())
                .collect(),
            level: task_and_child_map.level,
        }.into()
    }
}
```
We create a new `TaskAndChildTrees`, passing in the task from the child map and the level that we're currently on. Then for each of the child trees, we get the task and create another `TaskAndChildMap` which we instantly call `.into()` on, converting it to a `TaskTree`.

Finally, let's see the full conversion from `Vec<Task>` to `TaskTree`
```rust
impl TryFrom<Vec<Task>> for TaskTree {
    type Error = Report;

    fn try_from(tasks: Vec<Task>) -> eyre::Result<Self> {
        let mut root: Option<Task> = None;

        let mut children: HashMap<i64, Vec<Task>> = HashMap::default();

        let mut task_ids = Vec::<i64>::new();
```
We define try_from and create a few variables that we'll populate later

```rust
        for task in tasks.clone() {
            task_ids.push(task.id);
            match task.parent {
                None => {
                    if root.is_some() {
                        return Err(Report::msg("Multiple root tasks found"));
                    }
                    root = Some(task);
                }
                Some(parent) => {
                    children.entry(parent).or_insert(Vec::default()).push(task);
                }
            }
        }
```
We iterate through the task list to save the root task and make sure there is not more than 1. If there's a task without a parent, we know for sure that it's the root task...

```rust
        match root {
            None => {
                for task in tasks {
                    if let Some(parent) = task.parent {
                        if !task_ids.contains(&parent) {
                            return Ok(TaskAndChildMap {
                                task: &task,
                                child_map: &children,
                                level: 0,
                            }.into());
                        }
                    }
                }
                Err(Report::msg("No root task found"))
            }
```
Sometimes there won't be a root task by that method. If you select a subtask we should still render it, but there will not be a root. We find a task whose parent wasn't in that list to make sure, converting it through `TaskAndChildMap` if there is one. If we still don't get a root task, we must conclude that there are cycles and return an error.

```rust
            Some(root) => Ok(TaskAndChildMap {
                task: &root,
                child_map: &children,
                level: 0,
            }.into()),
        }
    }
}
```
If we found a root task the first time around, we'll do a similar conversion through `TaskAndChildMap` and return the result.

[^1]: In SQLx, the question mark denotes a parameter which we can fill in using rust at runtime. The parameter is properly scrubbed for SQL injection, making this by far my best way to provide parameters to SQL