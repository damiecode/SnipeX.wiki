After setting up the configuration the next thing is to start designing your game.
Note: You must create the design before you start working on any logics this helps you picture better what your game should be doing.

Next thing is to set up the game scene.
- Create a file and name it `gameScene.js`.
- create 3 functions, preload, create and update. Just like the titles of the functions, they explain what we are going to be putting inside each function.
- Next, we load all our images from our assets in the preload function.

`function preload () {`

  `this.load.image('bug1', '../../assets/images/bug_1.png');`

  `this.load.image('bug1', '../../assets/images/bug_2.png');`

  `this.load.image('bug1', '../../assets/images/bug_3.png');`

  `this.load.image('bug1', '../../assets/images/platform.png');`

  `this.load.image('bug1', '../../assets/images/codey.png');`

  `this.load.image('bug1', '../../assets/images/bugPellet.png');`

  `this.load.image('bug1', '../../assets/images/bugRepellent.png');`

`};`
- Next, we create the major elements of our game
- Define the gameState as an empty object.
  `const gameState = {};`

`function create () {`

	`gameState.active = true;`
	`this.input.on('pointerup', () => {`
		`if (gameState.active === false) {`
			`this.scene.restart();`
		`}`
	`})`

	`const platforms = this.physics.add.staticGroup();`
	`platforms.create(225, 490, 'platform').setScale(1, .3).refreshBody();`

	`gameState.scoreText = this.add.text(175, 482, 'Bugs Left: 24', { fontSize: '15px', fill: '#000000' });`

	`gameState.player = this.physics.add.sprite(225, 450, 'codey').setScale(.5);`
	
	`gameState.player.setCollideWorldBounds(true);`
	`this.physics.add.collider(gameState.player, platforms);`
	
	`gameState.cursors = this.input.keyboard.createCursorKeys();`
  `}`
`}`

I have added a whole lot of code but I'm going to explain them below, just follow.
- On the first line When `gameState.active` is true, the game is being played and not over. When `gameState.active` is false, then it's game over.
- When `gameState.active` is false, the game will listen for a `pointerup` event and restart when the event happens
- Create static platforms
- This displays the initial number of bugs, this value is initially hardcoded as 24 
- this uses the physics plugin to create dude, our player in the game.
- Create Collider objects
- Creates cursor objects to be used in update()

Next, We add the update function

`function update () {`

  `if (gameState.active) {`

    `if (gameState.cursors.left.isDown) {`
      `gameState.player.setVelocityX(-160);`
    `} else if (gameState.cursors.right.isDown) {`
      `gameState.player.setVelocityX(160);`
    `} else {`
      `gameState.player.setVelocityX(0);`
    `}`

    `if (Phaser.Input.Keyboard.JustDown(gameState.cursors.space)) {`
    `}`
  `}`

`};`

This explains the content of the update function
- If the game is active, then players can control Codey
- Execute code if the spacebar key is pressed



