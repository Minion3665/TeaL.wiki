# Design-concessions

## Using accessor methods for StateData structs (for trait implementations)

<https://stackoverflow.com/a/28219911/12293760>

<!-- spell-checker:words shepmaster -->
> While writing out accessor methods for struct members is tedious, it's
> important to note that the optimizer is likely to remove the function call,
> making it equally as efficient. – Shepmaster Jan 29, 2015 at 16:49
