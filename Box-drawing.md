One of the most complex-to-implement yet simple-looking parts of TeaL is the
tree drawing for subtask lists.

## What is it?
The tree drawing uses [unicode box drawing characters from
Wikipedia](http://en.wikipedia.org/wiki/Box_drawing_character) and uses a
complex algorithm to fetch a tree of tasks from the database and transform them
into a list which can be drawn in the TUI by TeaL.

![An example of tree drawing in practice](./box-drawing-example.png)
Looks simple, right? You're about to see how it's not as simple as it looks...

## Why do it?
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
### When lines disconnect
Why is this
![[Pasted image 20230208131641.png]]
easier than this?
![[Pasted image 20230208130815.png]]

Well, notice that in the first one the lines that need to be drawn only depend on the tasks above and below each task whereas on the second we would need some extra data to decide whether or not to draw the line down from "this is a grandchild task". Because of this, we need to have information for each task on whether it should or shouldn't connect

### Solving line disconnects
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
Otherwise if there is no task directly below we only need to draw the line connecting to the previous task:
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
Does the effect look slightly less simple now you know that tree traversal and a cleverly-written algorithm is needed to effectively render it (not to mention the thought that has to go into such a design to ensure clarity)? And that's without even considering [the SQL needed to get the tree in the first place](Fetching-subtask-trees)...

[^1]: Sets are datastructures that store an unordered collection of elements which can be added to or removed from. Sets cannot have duplicates and trying to add a duplicate is a no-op. Trying to remove an element which is not in the set is also a no-op.