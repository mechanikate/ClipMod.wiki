Prerequisites:
 * Learn how to [set up a project](https://github.com/mechanikate/clipmod/wiki/Your-First-Mod-%E2%80%90-Setting-up-a-Project)

There are 8 base strategies in vanilla Universal Paperclips, including "RANDOM" or "TIT FOR TAT".
ClipMod lets you implement additional strategies.
The `Strategy` class helps you implement these new strategies. 
Its constructor signature is as follows:
```js
class Strategy(name: String, moveFunction: (currentPos: int) -> int, moveDescription: String, pid: int, modid: String)
``` 
The meaning of each parameter is:
1. `name`: The name of the strategy, usually all caps, e.g. `"BEAT LAST"`
2. `moveFunction`: A function taking in 0 parameters and outputting an integer. There are some key values you can use:
     * `aa`: Your top-left payoff,
     * `ab`: Your top-right payoff,
     * `ba`: Your bottom-left payoff,
     * `bb`: Your bottom-right payoff,
     * `currentPos`: This is the 1 parameter to the function, and represents the position (left or top) you're in. Left is `1`, top is `2`,
     * `vMovePrev`: The previous move of the left player,
     * `hMovePrev`: The previous move of the top player.
3. `moveDescription`: A short synopsis on how your strategy works for the project you'll need to build for this strategy
4. `pid`: Shares `pid` values with `Project`s, TL;DR: don't put any duplicate values, decimals, or negative values
5. `modid`: The name of your mod in camelCase.

To actually use the strategy for testing and whatnot, use the class method `toProject` in the following format:
```js
Strategy.toProject(requiredOps: int, requiredProjects: String[])
```
Here's what each parameter means:
1. `requiredOps`: the operations needed to enable this strategy
2. `requiredProjects`: the `id` fields in `projects` for each of the projects required prior to enabling this strategy.
So if I wanted to require the "A100" strategy to enable this strategy, I'd use `projectButton60` as that is the `id` field of the `projects` entry for "A100".

Aftewards, you can just set this up the same way as a project:
```js
clipHooks.push(() => {
    new Strategy(...).toProject(...).setup();
});
```

## Example
For an example strategy, look at the following code:
```js
clipHooks.push(() => {
    new Strategy("ENIGMA", (a)=>{
        const biggestPayoff = findBiggestPayoff(); // calculate biggest payoff from vanilla implementation
        const greedyFactor = Math.random() >= 0.1; // will we be greedy?
        if(biggestPayoff == 1 || biggestPayoff == 3) return greedyFactor ? 1 : 2;
        return greedyFactor ? 2 : 1;
    }, "Be GREEDY 90% of the time and GENEROUS the other 10%", 2, "obsceneMod").toProject(5000, ["projectButton60"]).setup();
});
```
The 1st parameter is the name ("ENIGMA"), the 2nd is the logic, the 3rd is the description, the 4th is the ID of the strategy, the 5th is the mod ID. After that, we convert it to a project requiring 5000 ops and the "A100" strategy to be enabled, set it up, and we're home free.