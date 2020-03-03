Welcome to the SnipeX wiki 👋!
<h1 align="center">Welcome to SnipeX 👋</h1>

# Game Development steps
## Game Requirements
- Intermediate level of JavaScript
- Code editor
- Web browser
- Local webserver
- Assets – map in JSON format and images (you can use the ones coming with this tutorial files)

## Add dependencies
 - In your terminal run ```npm init -y``` to generate the package.json file.
 - Run ```npm install --dev webpack webpack-cli webpack-dev-server``` to add webpack dependencies.
 - Run ```npm install copy-webpack-plugin``` 
 - Make sure to create a gitignore file and add the node_modules to avoid so many files when pushing.
 - Next  ```npm install -D babel-loader babel-core @babel/preset-env``` for transpiling the code.
 - Lastly ```npm install phaser``` to get phaser in our project.
<br>

## Configuring webpack with babel
- Create a webpack.config.js file and add the following configuration
  ``` const path = require("path");
      const CopyWebpackPlugin = require("copy-webpack-plugin");
      const webpack = require("webpack");

      module.exports = {
        entry: {
          app: "./src/index.js",
          "production-dependencies": ["phaser"]
        },

        output: {
          path: path.resolve(__dirname, "build"),
          filename: "[name].js"
        },
        optimization: {
          splitChunks: {
            chunks: "all"
          }
        },
        module: {
          rules: [
            {
              test: /\.js$/,
              include: path.resolve(__dirname, "src/"),
              use: {
                loader: "babel-loader",
                options: {
                  presets: ["env"]
                }
              }
            }
          ]
        },

        plugins: [
          new CopyWebpackPlugin([
            {
              from: path.resolve(__dirname, "assets", "**", "*"),
              to: path.resolve(__dirname, "build")
            }
          ]),
          new webpack.DefinePlugin({
            "typeof CANVAS_RENDERER": JSON.stringify(true),
            "typeof WEBGL_RENDERER": JSON.stringify(true)
          })
        ],

        devServer: {
          contentBase: path.resolve(__dirname, "build")
        }
      };```
- Note: We are adding two javaScript files so we can bundle the phaser separately from the main JavaScript code. This is to avoid phaser from reloading all the time when we update our logic.
- Lastly, in configuration, Create an Html file and link the JS files to the Html.
<br>
This project is part of a series of projects to be completed by students of [Microverse](https://www.microverse.org/ 'The Global School for Remote Software Developers!').

SnipeX is created using vanilla JS and Phaser Js, It is a role-playing game.
 The search form uses a modified list from OpenWeather to suggest and validate the user's input.

The full project requirements
[- You must implement a **scoring system**, so that when the user completes a game they are given a score (number)
 - You should [use this service API](https://www.notion.so/microverse/Leaderboard-API-service-24c0c3c116974ac49488d4eb0267ade3) to save the score associated with the game and the user name and display a leaderboard (as a Phaser scene)
- The README must include a description of how the game was designed and developed, as well as for instructions on how to run the game in a local environment. The instructions in the README about the game design and development should be written in a way that they are **understandable for non-technical people**.
- The game must be deployed to a server so that it was accessible online.

## Built With

- JavaScript (ES6)
- HMTL
- CSS
- npm
- webpack

### ✨ [Live Demo](https://rawcdn.githack.com/damiecode/Weather-App/feature/SnipeX/dist/index.html)

## Usage

> Clone the repository to your local machine

```sh
$ git clone https://github.com/damiecode/SnipeX.git
```

> cd into the directory, install dependencies, build and start

```sh
$ cd SnipeX
$ npm install
$ npm run build
$ npm run start
```

> Open `http://127.0.0.1:8080` using your favorite browser, if it doesn't open automatically.

## Authors

👤 **Damilola Ale**

- Github: [@damiecode](https://github.com/damiecode)
- Twitter: [@iamlildamski](https://twitter.com/iamlildamski)

## 🤝 Contributing

Contributions, issues and feature requests are welcome!<br />Feel free to check [issues page](https://github.com/damiecode/SnipeX/issues).

1. Fork it (https://github.com/damiecode/SnipeX/fork)
2. Create your working branch (git checkout -b [choose-a-name])
3. Commit your changes (git commit -am 'what this commit will fix/add/improve')
4. Push to the branch (git push origin [chosen-name])
5. Create a new Pull Request

## Show your support

Give a ⭐️ if you like this project!

## Contact me

I am looking for my next opportunity. Reach out to me if you are looking to hire!
_codenlyn@gmail.com_
