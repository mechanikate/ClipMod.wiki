Prerequisites:
 * Learn how to [set up a project](https://github.com/mechanikate/clipmod/wiki/Your-First-Mod-%E2%80%90-Setting-up-a-Project)

There are 8 base strategies in vanilla Universal Paperclips, including "RANDOM" or "TIT FOR TAT".
ClipMod lets you implement additional strategies.
The `addStrategy` method from `Mod` helps you implement these new strategies. 
Its method signature is as follows:
```js
Mod.addStrategy(name: String, moveFunction: (currentPos: int) -> int, moveDescription: String, price: Object, requirement: Object)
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
4. `price`: Same as `addProject`'s price parameter
5. `requirement`: Same as `addProject`'s requirements parameter
Once this method is ran, it will automatically be set up for you, unlike v1.0.0 where you had to put it in `clipHooks`.

## Example
For an example strategy, look at the following code:
```js
myMod.addStrategy(
        "ENIGMA", // strat name
        ()=>{ // function that determines which option to pick (cooperate or defect)
                const biggestPayoff = findBiggestPayoff(); // base function from GREEDY to find the biggest payoff option
                const greedyFactor = Math.random() >= 0.1; // will we be greedy?
                if(biggestPayoff == 1 || biggestPayoff == 3) return greedyFactor ? 1 : 2; // GENEROUS is the polar oppposite of GREEDY, so we can just use a ternary operator to swap between them, combined with the base logic from the GREEDY strat for the rest of this function
                return greedyFactor ? 2 : 1;
        },
        "Be GREEDY 90% of the time and GENEROUS the other 10%", // description for the project (if you make one, which you should)
        {
                operations: 5000,
                projecta: ["projectButton60"]
        },
        { // list of dependencies in "projects" ID array that must be bought before this
                operations: 1000,
                projects: ["projectButton60"] // this is the ID for "New Strategy: A100"
        }
);

```
The 1st parameter is the name ("ENIGMA"), the 2nd is the logic, the 3rd is the description, the 4th is the ID of the strategy, the 5th is the mod ID. After that, we convert it to a project requiring 5000 ops and the "A100" strategy to be enabled, and we're home free.