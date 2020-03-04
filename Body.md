After setting up the configuration the next thing is to start designing your game.
Note: You must create the design before you start working on any logics this helps you picture better what your game should be doing.

Next thing is to set up the game scene.
- Create a file and name it `gameScene.js`.
- create 3 functions, preload, create and update. Just like the titles of the functions, they explain what we are going to be putting inside each function.
- Next, we load all our images from our assets in the preload function.

``const preload = () => {``
   ``this.load.image('bug1', '../../assets/images/bug_1.png');``
   ``this.load.image('bug1', '../../assets/images/bug_2.png');``
   ``this.load.image('bug1', '../../assets/images/bug_3.png');``
   ``this.load.image('bug1', '../../assets/images/platform.png');``
   ``this.load.image('bug1', '../../assets/images/dude.png');``
   ``this.load.image('bug1', '../../assets/images/bugPellet.png');``
   ``this.load.image('bug1', '../../assets/images/bugRepellent.png');``
   ``this.load.image('bug1', '../../assets/images/corona_up.png');``
``};``

