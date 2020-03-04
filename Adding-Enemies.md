In Bug Invader, there are 3 rows and 8 columns of enemies.

In create(), let’s create these enemies, call this.physics.add.group() and assign it to gameState.enemies.

We’ll use gameState.enemies to create our bugs.

`gameState.enemies = this.physics.add.group();`

Next, We’re going to use nested for loops to create our rows of enemies. Let’s start on the outer for loop that:

- uses yVal as a counter that starts at 1.
- continues running for as long as yVal is less than 4.
- increases yVal by 1 for every iteration.

`for (let yVal = 1; yVal < 4; yVal += 1) {`

  `}`


Next,Inside the for loop from the previous step, we’re going to create another for loop to creates the columns of enemies. This loop:

- uses xVal as a counter that starts at 1.
- continues running for as long as xVal is less than 9.
- increases xVal by 1 for every iteration.

`for (let yVal = 1; yVal < 4; yVal += 1) {`
    `for (let xVal = 1; xVal < 9; xVal += 1) {`

    `}`
  `}`


Inside the nested for loop, call gameState.enemies.create() with the arguments (in the following order):

- 50 * xVal
- 50 * yVal
- 'bug1'
The first two arguments will provide adequate spacing between the bugs. Save your code to see your created bugs falling down!

`for (let yVal = 1; yVal < 4; yVal += 1) {`
    `for (let xVal = 1; xVal < 9; xVal += 1) {`
      `gameState.enemies`
        `.create("50 * xVal", "50 * yVal", "bug1")`
    `}`
  `}`
We don’t want our bugs to fall down immediately and we’ll get to making the bugs move later. For now, let’s make sure they stay up and scale them down a little.

- Chain .setScale(.6) to the just added gameState.enemies.create() method. This will make the bug sprites 60% the size of the original.

- Then, chain another method, .setGravityY(-200) to counteract the game’s gravity and make the bugs stay up.

`for (let yVal = 1; yVal < 4; yVal += 1) {`
    `for (let xVal = 1; xVal < 9; xVal += 1) {`
      `gameState.enemies`
        `.create("50 * xVal", "50 * yVal", "bug1")`
        `.setScale(0.6)`
        `.setGravityY(-200);`
    `}`
  `}`