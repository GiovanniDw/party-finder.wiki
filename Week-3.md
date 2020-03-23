# Start Building your feature

## Routes to implement

- `/login`  

- `/register`  

- `/logout`  

- `/onboarding`  

- `/profile`    

- `/profile/edit`   

- `/`   

- `/users/like/:id`   

- `/users/dislike/:id`    

- `/games`  

- `/games/search/`    

- `/games/add/:id`    

- `/games/remove/:id`     

## Templates

# Technical Research

## Templating engines

- [CoffeeKup](http://coffeekup.org/)- Markup as CoffeeScript.
- [EJS](https://github.com/visionmedia/ejs)- Embedded JavaScript templates
- [Haml-js](https://github.com/creationix/haml-js)- Haml ported to server-side Javascript. This is a traditional server-side templating language.
- [Haml.js](https://github.com/visionmedia/haml.js)- Faster / Express compliant Haml implementation
- [Jade](http://jade-lang.com/)- Robust, elegant, feature rich template engine for Node.js.
- [JQTpl](https://github.com/kof/node-jqtpl)- Port of jQuery's Template Engine to Node.js.
- [Mu2](https://github.com/raycmorgan/Mu)- A Mustache template engine for Node.js.
- [Swig](https://github.com/paularmstrong/swig)- Swig is a template engine inspired by the Django syntax.
- [Templ8](https://github.com/constantology/Templ8)- JavaScript client/server template engine.
- [Whiskers](https://github.com/gsf/whiskers.js)- A mustachioed templating library.



| (click to toggle)                                                                         | CoffeeKup | EJS | Haml-js | Haml.js | Jade | JQTpl                                                                       | Mu2                                                                      | Swig | Templ8 | Whiskers |
| ----------------------------------------------------------------------------------------- | --------- | --- | ------- | ------- | ---- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ---- | ------ | -------- |
| Express Support                                                                           | ✔         | ✔   | ✖       | ✔       | ✔    | ✔                                                                           | ✖                                                                        | ✔    | ✔      | ✔        |
| Browser Support                                                                           | ✔         | ✖   | ✔       | ✔       | ✔    | [✜](http://paularmstrong.github.io/node-templates/index.html#jqtpl-browser) | [✜](http://paularmstrong.github.io/node-templates/index.html#mu-browser) | ✔    | ✔      | ✔        |
| Available via npm                                                                         | ✔         | ✔   | ✔       | ✔       | ✔    | ✔                                                                           | ✔                                                                        | ✔    | ✔      | ✔        |
| Variable Filters                                                                          | ✖         | ✔   | ✖       | ✖       | ✖    | ✖                                                                           | ✖                                                                        | ✔    | ✔      | ✖        |
| Shorthand HTML Syntax                                                                     | ✔         | ✖   | ✔       | ✔       | ✔    | ✖                                                                           | ✖                                                                        | ✖    | ✖      | ✖        |
| Extends / Block Template Inheritance                                                      | ✖         | ✖   | ✖       | ✖       | ✔    | ✖                                                                           | ✖                                                                        | ✔    | ✔      | ✖        |
| Escapes Output                                                                            | ✖         | ✔   | ✔       | ✔       | ✔    | ✔                                                                           | ✔                                                                        | ✔    | ✖      | ✖        |
| Iteration                                                                                 | ✔         | ✔   | ✔       | ✔       | ✔    | ✔                                                                           | ✔                                                                        | ✔    | ✔      | ✔        |
| `if/else`Conditionals                                                                     | ✔         | ✔   | ✔       | ✔       | ✔    | ✔                                                                           | [✜](http://paularmstrong.github.io/node-templates/index.html#mu-ifelse)  | ✔    | ✔      | ✔        |
| `else if`Conditionals                                                                     | ✔         | ✔   | ✔       | ✖       | ✔    | ✖                                                                           | ✖                                                                        | ✔    | ✔      | ✖        |
| Extendable Tags, Logic, and/or Filters                                                    | ✔         | ✖   | ✖       | ✖       | ✖    | ✔                                                                           | ✖                                                                        | ✔    | ✔      | ✖        |
| Partials / Includes[✜](http://paularmstrong.github.io/node-templates/index.html#partials) | ✔         | ✔   | ✔       | ✔       | ✔    | ✔                                                                           | ✔                                                                        | ✔    | ✔      | ✔        |

### [EJS](https://ejs.co)

EJS is a simple templating language that lets you generate HTML markup with plain JavaScript.  

### Install

Easy to instal with NPM

```
$ npm install ejs
```

#### Features

- Complies with the Express view system
- Static caching of intermediate JavaScript
- Unbuffered code for conditionals etc `<% code %>`
- Escapes html by default with `<%= code %>`
- Unescaped buffering with `<%- code %>`
- Supports tag customization
- Filter support for designer-friendly templates
- Includes
- Client-side support
- Newline slurping with `<% code -%>` or `<% -%>` or `<%= code -%>` or `<%- code -%>`

#### Example:

```html
<% if (user) { %>
    <h2><%= user.name %></h2>
<% } %>
```

### [PUG](https://github.com/pugjs/pug)

Pug is a high-performance template engine heavily influenced by Haml and implemented with JavaScript for Node.js and browsers. 

#### Install

```
$ npm install pug-cli -g
```

#### Syntax

```pug
doctype html
html(lang="en")
  head
    title= pageTitle
    script(type='text/javascript').
      if (foo) bar(1 + 5)
  body
    h1 Pug - node template engine
    #container.col
      if youAreUsingPug
        p You are amazing
      else
        p Get on it!
      p.
        Pug is a terse and simple templating language with a
        strong focus on performance and powerful features.
```

***

## npm Packages

### Dependencies

- [expressjs](https://github.com/expressjs/express) - Fast, unopinionated, minimalist web framework for node.
  - [express-session](https://github.com/expressjs/session)
  - [multer](https://github.com/expressjs/multer) - Multer is a node.js middleware for handling `multipart/form-data`, which is primarily used for uploading files.
  - [body-parser](https://github.com/expressjs/body-parser) - Parse incoming request bodies in a middleware before your handlers, available under the req.body property.
  - [cookie-parser](https://github.com/expressjs/cookie-parser) - Parse Cookie header and populate req.cookies with an object keyed by the cookie names.
- [ejs](https://github.com/mde/ejs) - Embedded JavaScript templates.
- [dotenv](https://github.com/motdotla/dotenv#readme) - Dotenv is a zero-dependency module that loads environment variables from a .env file into process.env.
- [mongoose](https://github.com/Automattic/mongoose) - Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. Mongoose supports both promises and callbacks.
  - [mongoose-autopopulate](https://github.com/mongodb-js/mongoose-autopopulate) - Always populate() certain fields in your mongoose schemas
- [passport](https://github.com/jaredhanson/passport) - Passport is Express-compatible authentication middleware for Node.js.
  - [passport-local](http://www.passportjs.org/packages/passport-local/) - The local authentication strategy authenticates users using a username and password.
  - [connect-flash](https://github.com/jaredhanson/connect-flash#readme) - show any authentication error messages in our login form.
  - [bcrypt](https://github.com/kelektiv/node.bcrypt.js#readme) - bcrypt is the hashing algorithm to protect stored credentials.
- [apicalypse](https://github.com/igdb/node-apicalypse) - A simple client for creating Apicalypse queries.

### devDependencies

- [nodemon](https://github.com/remy/nodemon/) - nodemon is a tool that helps develop node.js based applications by automatically restarting the node application when file changes in the directory are detected.
- [node-sass](https://github.com/sass/node-sass) - node-sass allows you to natively compile .scss files to css at incredible speed and automatically via a connect middleware.
- [ejs-lint](https://github.com/RyanZim/EJS-Lint) - Linter/Syntax Checker for [EJS Templates](https://github.com/mde/ejs).

***

### [Mongoose](https://mongoosejs.com)

Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

Connect to DB

```js
var db = mongoose.connection;
db.on('error', console.error.bind(console, 'connection error:'));
db.once('open', function() {
  // we're connected!
});
```

### [Passportjs](https://github.com/jaredhanson/passport)

PassportJS is a Node package intended to be used with the ExpressJS web applications. It can be dropped into your application to add authentication support. Your application will instruct PassportJS to use one or more Strategies.

#### Strategies

A Strategy is like middleware for PassportJS that attempts to authenticate a user based on a request. How the Strategy authenticates a user is dependent on the Strategy implementation you decide to use.

#### Sign in using username and password

Use the [passport-local](https://github.com/jaredhanson/passport-local) package for the LocalStrategy. Users will simply authenticate using a username and password, and you'll configure the strategy on how to find the user in your database and then check the provided password is correct.

*** 

### [apicalypse](https://github.com/igdb/node-apicalypse)

I will use apicalypse to show games the user can add to their profile. The user can also search for games. 

Example:

```js
const requestOptions = {
    queryMethod: 'url',
    method: 'post', // The default is `get`
    baseURL: 'https://myapi.com',
    headers: {
        'Accept': 'application/json'
    },
    responseType: 'json',
    timeout: 1000, // 1 second timeout
    auth: { // Basic auth
        username: 'janedoe',
        password: 's00pers3cret'
    }
};

const response = await apicalypse(requestOptions)
    .fields('name,movies,age')
    .limit(50)    
    .query('age > 50 & movies != n')
    // After setting the baseURL in the requestOptions,
    // you can just use an endpoint in the request
    .request('/actors'); 

console.log(response.data);
```


