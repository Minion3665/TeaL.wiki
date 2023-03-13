# Analysis
## Project brief

### Summary

**TeaL** is a task manager for your terminal, it contains both a CLI and TUI
interface, with various features centered around keeping track of, organizing,
and staying up-to-date with your tasks.

### The problem

<!-- spell-checker:words Taskwarrior -->

There are currently no good and easy-to-use long-term task managers for
terminals. As power-users spend a great deal of time in a terminal but will not
necessarily want existing solutions (such as Taskwarrior) due to a lack of
ease-of-use, bugs and bloat. This project will develop a text-based task manager
with both a TUI ([text-based user
interface](https://en.wikipedia.org/wiki/Text-based_user_interface)) for easier
first-time usage, as well as a CLI (command-line interface) for scripting or
quick additions where speed may be preferable to look & feel.

### Research about the problem

#### Interviews

<!-- spell-checker:words dealbreakers -->

Although I will only have a single client (**PineappleFan**) I have considered
multiple stakeholders who could use my project. My client's decision is, of
course, final no matter the desires of other stakeholders however in matters my
client does not care about it is nice to support other use-cases.

For my initial research, I spoke to all of my potential users and asked them
what features were most important to them and what features would be
dealbreakers if they were missing or present. Of the users I polled they fell
into a few categories, which I've named by the most prominent user in each.

##### The stakeholders

**PineappleFan** is a user and my main client, and while they try to use GUIs
where possible they always have a terminal near them. They don't want to spend
time learning a new tool, so ease-of-first-time-use and quality of the TUI
matters a lot to them.

**SpyHoodle** is a power user. She likes simple pieces of software that do one
thing and do it well. She has a specific way of organizing tasks that she likes
("Getting Things Done") and needs a task manager to allow her to use this
workflow. She wants a task manager that is fast, native to her devices and
private.

**RubyRed** is a user with similar complexity desires to PineappleFan. She finds
it difficult to get into routines, so wants a task manager that is easy to use
and lets her integrate it into her existing workflows. She knows Rust and would
like to contribute code provided the codebase is easily understandable and
extendable.

#### Existing solutions

##### Taskwarrior

<!-- spell-checker:words antifeature,reimplements -->

- Taskwarrior is a good program
- However, it has a lot of features that are not all particularly easily
  exposed, for example it's [not clear when filters will or won't be applied to
  the point where I'm not sure if this is a
  bug](https://github.com/GothenburgBitFactory/taskwarrior/issues/2917), an
  antifeature for **PineappleFan** and **RubyRed**
- Taskwarrior also exposes some unnecessary features, which can make it less
  easy to find what you want- e.g. it [lets you use it as a
  calculator](https://taskwarrior.org/docs/commands/calc/), an antifeature for
  **SpyHoodle**
- Taskwarrior reimplements some features like aliases, an antifeature for
  **SpyHoodle**
- Sync between devices is complex

##### pomofocus.io

- Pomofocus.io is a good website
- However, it does not do long-term task management, which means it does not
  meet this brief
- It's also not a native app (an antifeature for **SpyHoodle**) and isn't
  terminal-based (an antifeature for **RubyRed**)

##### stackToDo

- I love stackToDo
- However, it once again doesn't do long-term task management
- While I might add a stack feature into TeaL in the long-term (or possibly make
  it as a plugin), stackToDo is not a viable alternative

##### Google Calendar

- Google calendar is alright
- It synchronizes online, which is both a feature (for **PineappleFan**) and an
  antifeature (for **SpyHoodle**) as this means that Google has access to your
  calendar
- It can be shared as an `.iCal`, meaning that it would be possible to export
  into terminal-based clients
- It requires internet, an antifeature for **RubyRed**
- It has cross-platform support, a feature for **SpyHoodle**

##### dtask

- dtask is built to be similar to taskwarrior but without some of the issues
  that taskwarrior has
- There's not really a TUI, so one still has to learn various commands in order
  to use it (an antifeature for **PineappleFan**)

##### tasklite

- TaskLite is simpler and faster than taskwarrior, a feature for **SpyHoodle**
- It doesn't contain a TUI, an antifeature for **RubyRed** and
  **PineappleFan**

##### todo.txt

- Incredibly simple, a feature for **SpyHoodle**
- Very portable, a feature for **SpyHoodle**
- Doesn't allow organization of tasks into subtasks, an antifeature for
  **RubyRed**

### Keeping it simple

From past projects I've completed, especially the EPQ, I know that it is
important for me to make a simple product first which is submittable and then
expand later if there is more time and features which I want to add.
Additionally, **SpyHoodle** cares about keeping to core features, which aligns
well with this goal.

### Stated goals

<!-- spell-checker:words Taskwarrior's -->

1. Write a task list with both a command-line interface and text-based interface
   1. Store basic information about tasks[^1] [^2] [^3]
      1. Use a SQL database to store task information
      2. Store the database on a users' computer rather than on a cloud-based
         service[^1]
   2. Allow retrieval of tasks[^1] [^2] [^3]
   3. Store task progress and completion[^1] [^2] [^3]
   4. Allow retrieval of task progress and completion[^1] [^2] [^3]
   5. Allow cleanup of old tasks[^1] [^2] [^3]
2. Allow subtasks for better organization of tasks, as well as task
   decomposition[^1] [^2] [^3]
3. Allow sorting and filtering tasks to quickly manage a long list[^1] [^2] [^3]
   1. Allow filtering based on due date
   2. Allow filtering based on title
   3. Allow filtering based on description
   4. Allow filtering based on completion status
   5. Allow filtering based on parent task
4. Be open-source, accepting helpful contributions throughout[^1] [^3]
5. Keep it intuitive. The TUI should be easy for new users to pick up[^2]
6. Keep it documented. The CLI and TUI should both have documentation teaching
   you about how to use them[^1] [^2]
<!-- 7. Keep it simple. Do not add bloat features (like taskwarrior's calculator). If
   there is time for bloat features, instead develop a plugin system to allow
   users to add their own bloat features[^1] -->

[^1]: Feature for **SpyHoodle**
[^2]: Feature for **PineappleFan**
[^3]: Feature for **RubyRed**

## Attribution

<!-- spell-checker:words Maddie,SpyHoodle,jimmybilly -->

- Maddie (@SpyHoodle), [#1 (spelling
  fix)](https://github.com/Minion3665/TeaL/pull/1)
- /u/jimmybilly100: [Provided me with a copy of Stanley easter
  egg](https://www.reddit.com/r/ProgrammerHumor/comments/xkfv92/comment/ipdta72/)
- [ytop](https://github.com/cjbassi/ytop): Gave me [an example of text input in
  tui-rs](https://github.com/cjbassi/ytop/blob/master/src/main.rs#L186)
- [tui-rs](https://github.com/fdehau/tui-rs): My TUI library, used both for its
  abilities and high-quality documentation and examples

# Documented design
## Box drawing
One of the most complex-to-implement yet simple-looking parts of TeaL is the
tree drawing for subtask lists.

### What is it?
The tree drawing uses [unicode box drawing characters from
Wikipedia](http://en.wikipedia.org/wiki/Box_drawing_character) and uses a
complex algorithm to fetch a tree of tasks from the database and transform them
into a list which can be drawn in the TUI by TeaL.

![An example of tree drawing in practice](./box-drawing-example.png)
Looks simple, right? You're about to see how it's not as simple as it looks...

### Why do it?
Although this sounds like quite a lot of effort for such a small feature, my
client was particularly interested in subtasks, and told me that it was
essential to draw them in a clear and effective way. The same tree without the
box drawing characters looks like this:

![An example of purely using indents](./box-drawing-indents-only.png)

As you can see, it's a lot harder to see both what level tasks are on. Avoiding
drawing lines between the levels also makes it harder to see the hierarchy: you
don't immediately see level 1 and level 2 as linked.

## Early prototypes
![[Pasted image 20230208125656.png]]
Early versions of using box-drawing for representing task trees were both trivial and bad. 

It looks largely alright on the same task list we saw earlier, although you'll notice that the lines have a break in them which makes it difficult to tell which level tasks `5.2`, `5.3`, `4.2` and `4.3` are on.

Indeed in the previous photo I actually shifted the tasks by a level. Here's the real list:
![[Pasted image 20230207153612.png]]
Did you notice? How long did it take?

Additionally, it would be nicer to have subtasks coming from the parent tasks rather than a line that connects all tasks to make it even easier to tell where the tasks come from
#### When lines disconnect
Why is this
![[Pasted image 20230208131641.png]]
easier than this?
![[Pasted image 20230208130815.png]]

Well, notice that in the first one the lines that need to be drawn only depend on the tasks above and below each task whereas on the second we would need some extra data to decide whether or not to draw the line down from "this is a grandchild task". Because of this, we need to have information for each task on whether it should or shouldn't connect

#### Solving line disconnects
Converting a tree to a flattened list of tasks
```rust
impl From<TaskTreeElement> for Vec<FlatTaskTreeElement> {
    fn from(tree: TaskTreeElement) -> Self {
        let mut result: Vec<FlatTaskTreeElement> = vec![FlatTaskTreeElement {
            level: tree.task_tree.level,
            task: Task::from(&tree.task_tree),
            last_under_parent: tree.last_under_parent,
        }];
        let children_length = tree.task_tree.children.len();
        for (index, child) in tree.task_tree.children.into_iter().enumerate() {
            result.append(&mut TaskTreeElement{
                task_tree: child,
                last_under_parent: index + 1 == children_length,
            }.into());
        }

        result
    }
}
```

And calculating how lines are indented
```rust
let mut all_indent_lines: Vec<HashSet<usize>> = vec![HashSet::new()];

for line in task_tree.clone().into_iter().skip(1) {
	let mut previous_indent_lines = all_indent_lines[all_indent_lines.len() - 1].clone();

	if line.last_under_parent {
		previous_indent_lines.remove(&line.level);
	} else {
		previous_indent_lines.insert(line.level);
	}

	all_indent_lines.push(previous_indent_lines);
}
```

These two snippets of code hold the core of the solution to the indentation problem. 

Initially our tasks are stored in a tree (`TaskTreeElement` has an array of children). We recursively traverse this tree, adding the tasks to a vector of tasks. For each task we also check if it is the last task under the parent, this will be essential later.

When calculating how our lines are indented we take our vector of tasks and iterate through it. We skip the first item as each comparison needs to be able to take the previous task's lines and copy them: the first task could not do this. Instead our vector starts with a new empty set[^1]. For each task after the first we add an indentation line unless it's the last task in which case we make sure that the set *does not* contain a line at that position.

Here's how those lines are used:
```rust
Span::raw(format!(
	"{}{}{} ",
	if line.level == 0 { "" } else { "   " },
	(0..line.level).skip(1).map(
		|level| {
			if indent_lines.contains(&level) {
				"│    "
			} else {
				"     "
			}
		}
	).collect::<Vec<&str>>().join(""),
	box_drawing_character,
))
```
As you can see, we draw some indentation and then the current box drawing character. The indent lines are used to draw extra lines in the indentation if needed, letting us connect tasks which are far apart but avoid drawing extra lines when there aren't any more tasks at the same level (if it is the last task under the parent).

Finally, let's wrap up the loose end of how we pick the box drawing character:
```rust
let box_drawing_character = match (box_drawing_top, box_drawing_bottom, line.last_under_parent) {
	(BoxDrawing::EndOfList, BoxDrawing::Dedented, _) => unreachable!(),
	(BoxDrawing::EndOfList, _, _) => "",
	(
		_,
		BoxDrawing::Indented,
		false
	) => "├─",
	(
		_,
		BoxDrawing::EndOfList | BoxDrawing::Indented | BoxDrawing::Dedented,
		_
	) => "└─",
	(_, BoxDrawing::Equal, _) => "├─",
};

```

If the box is at the top of the list, it can't be indented so we don't need a box drawing character:
```rust
	(BoxDrawing::EndOfList, _, _) => "",
```
If the next line is indented but not at the end of the list we know that we need to draw an extra downwards line to connect with the lines in the indentation:
```rust
	(
		_,
		BoxDrawing::Indented,
		false
	) => "├─",
```
Otherwise, if there is no task directly below we only need to draw the line connecting to the previous task:
```rust
	(
		_,
		BoxDrawing::EndOfList | BoxDrawing::Indented | BoxDrawing::Dedented,
		_
	) => "└─",
```
Finally, a task directly below means we need to draw the extra downwards line again:
```rust
	(_, BoxDrawing::Equal, _) => "├─",
```

Rust match statements are exhaustive, meaning we must provide a definition for every path. Therefore, we define a case which says that a box at the top where the next line is indented is impossible:
```rust
	(BoxDrawing::EndOfList, BoxDrawing::Dedented, _) => unreachable!(),
```

Additionally, the last 2 cases cover all values of the enum between them so the code is permitted to compile.

Putting it all together and adding the task descriptions you get the excellent tree seen in this image:
![An example of tree drawing in practice](./box-drawing-example.png)
Does the effect look slightly less simple now you know that tree traversal and a cleverly-written algorithm is needed to effectively render it (not to mention the thought that has to go into such a design to ensure clarity)? And that's without even considering the SQL needed to get the tree in the first place...

[^1]: Sets are datastructures that store an unordered collection of elements which can be added to or removed from. Sets cannot have duplicates and trying to add a duplicate is a no-op. Trying to remove an element which is not in the set is also a no-op.

## Fetching subtask trees (for box drawing)

I've just wrote about how TeaL draws subtask trees and I will later write about how TeaL uses and ensures the validity of SQL, but neither of those mention the complexity of the SQL we need to use to get the data we need or how we convert that returned data into a tree.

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

# Testing and ensuring validity of my code

No NEA would be complete without some tests to make sure that my program works and that the objectives were achieved. Here's mine.

## Features of my technology choices
It's possible to get quite far in ensuring validity without writing tests. Certain classes of bugs can be eliminated entirely at compile time if the language is able to restrict what you can write in such a way that they are unimplementable.

### Rust's enums
For my project's UI, much of the logic boils down to a state machine. I then use rust's `match` expression, which works somewhat similarly to python's match or to a switch case in something like C# (although there are a few key differences). The one which is important here is that in rust it is impossible to compile a non-exhaustive match statement: rust will check at compile time if all the cases in your enum are covered. Therefore, I won't need to write tests to check if my program's state machine is missing any cases. It is still possible to write cases containing incorrect logic.

### SQLx's macros
TeaL stores its data in a [SQLite](https://sqlite.org/index.html) database. SQLite avoids users needing to
install a SQL server while still keeping data in a standard and relational
format. It achieves this by keeping data in a file which is read by SQL clients.

For accessing SQLite, I'm using [SQLx](https://github.com/launchbadge/sqlx). It lets me write queries in SQL while having checks on the level of [ORMs](https://stackoverflow.com/a/1279678/12293760): if I write a query that doesn't run or isn't typed correctly, [SQLx will tell me about the error and prevent compilation until I fix it](https://github.com/launchbadge/sqlx#sqlx-is-not-an-orm).

![SQLx refusing to compile a broken query](https://user-images.githubusercontent.com/34243578/212664442-1e28cfdb-3248-407f-98a8-27d4ab8649f0.png)

This ensures that my queries are valid, although it doesn't ensure that they are correct. For that, we'll need to rely on unit testing...

## Unit testing

## Manual testing