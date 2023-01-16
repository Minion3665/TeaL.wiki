TeaL represents every possible state in a series of enums

![some of TeaL's states](https://user-images.githubusercontent.com/34243578/212646444-be321b74-8916-4492-94ca-fb7250194f69.png)

TeaL stores other information related to the state in a struct attached to each
enum value (e.g. DisplayingTasksData in the screenshot above)

This lets me easily ensure that TeaL cannot get into a state which it isn't
meant to: they are unrepresentable
