`Projects` have a lot of confusing parameters, but my goal here will be to demystify them as much as possible.
The class constructor looks like this:
```js
Mod.addProject(name: String, description: String, price: Object, requirement: Object, todo: Function -> void)
```
Let's go through these one by one:
1. `name`: The display name of the project, e.g. `"WireBuyer"`
2. `description`: The display description of the project, e.g. `"Automatically purchases wire when you run out"`
3. `price`: The amounts of things lost (as opposed to amount of things needed to be discovered, like `requirements`) when you buy the project, e.g. `{operations:7000}`
4. `requirements`: When can this upgrade be seen in the available projects list? Same format as `price`.
5. `display`: The message to send in the terminal when you buy this upgrade, e.g. `"WireBuyer activated"`
6. `todo`: A function without a return to run when you buy an upgrade, e.g. `() => { boostLvl++; }`

After you run the `addProject` method using the above guidelines, it will automatically be set up for you, unlike v1.0.0 where you needed to run `.setup()` in a hook.