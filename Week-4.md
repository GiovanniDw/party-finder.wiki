# Linting Research

## Linting is commonly used to enforce a consistent 'code style', what do we mean by that?

> Linting is the process of running a program that analyzes your code for programmatic and stylistic errors. 
> A linting tool, or a linter, marks or flags any potential errors in your code such as syntax errors or incorrectly spelled variable names. 
> This can save time and help you write better code.  



## Common tools for 'linting' & How to integrate these tools?

### [JSLint](http://www.jslint.com/help.html)

### [JSHint](https://jshint.com) - JSHint is a program that flags suspicious usage in programs written in JavaScript.

> The extension looks for a jshint module in the current directory and in the global package location. You can install jshint locally with npm install jshint or globally with npm install -g jshint. If your jshint module is in a different location, use the jshint.nodePath setting to specify the correct path. The jshint.packageManager setting can be used to specify which package manager you are using, npm


### JSCS

### [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)    
ESLint statically analyzes your code to quickly find problems. ESLint is built into most text editors and you can run ESLint as part of your continuous integration pipeline.

You can install ESLint using npm or yarn:

```
npm install eslint --save-dev

# or

yarn add eslint --dev
```
You should then set up a configuration file:

```$ npx eslint --init```
After that, you can run ESLint on any file or directory like this:

```$ npx eslint yourfile.js```
It is also possible to install ESLint globally rather than locally (using `npm install eslint --global`). However, this is not recommended, and any plugins or shareable configs that you use must be installed locally in either case.

## How can you integrate these tools in your own project?

Linters can be installed using npm or another package manager.   
Linters can be used from the command line by passing in files.  
Linters are also available as plugins for tools and sometimes they are directly integrated into editors.

## What are the difference between syntax and stylistic errors?

## Investigate EditorConfig. What could be the advantage of using it alongside a linter in your project?

# Linting Setup

## editorconfig

## eslint

## stylelint

# Extensions

## Theme

![theme](assets/theme.png)  
![icons](assets/theme-icons.png)

## Functionality Extensions

![auto-rename](assets/beautify.png)
![auto-rename](assets/sass.png)
![auto-rename](assets/color-hl.png)
![auto-rename](assets/ejs-lang.png)
![auto-rename](assets/html-snip.png)
![auto-rename](assets/markdown.png)

## Tweaking settings & Shortcuts

# Requirements List

- Must have
- Should have
- Could have
- Won't have 
