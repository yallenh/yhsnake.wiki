Welcome to the yhsnake wiki!

Setting ES6 with Webpack and Babel
---
* https://facebook.github.io/react/docs/getting-started.html#using-react-from-npm
* https://www.twilio.com/blog/2015/08/setting-up-react-for-es6-with-webpack-and-babel-2.html

### 1. Install dependencies
```
// init package.json
$ npm init

// react
$ npm install --save react
$ npm install --save react-dom

// webpack with dev server
$ npm install --save-dev webpack
$ npm install webpack-dev-server

// babel loader
$ npm install --save-dev babel-loader
$ npm install --save-dev babel-core
$ npm install --save-dev babel-preset-es2015
$ npm install --save-dev babel-preset-react
```


### 2. Write your `webpack.config.js`

```
var path = require('path');
var webpack = require('webpack');
 
module.exports = {
  entry: './main.js',
  output: {
    path: path.resolve(__dirname, 'public'),
    publicPath: '/public/',
    filename: 'bundle.js'
  },
  module: {
    loaders: [
      {
        test: /.js?$/,
        loader: 'babel-loader',
        exclude: /node_modules/,
        query: {
          presets: ['es2015', 'react']
        }
      }
    ]
  },
};
```

### 3. Write your code and check
```
$ ./node_modules/.bin/webpack-dev-server
```
http://localhost:8080/public/