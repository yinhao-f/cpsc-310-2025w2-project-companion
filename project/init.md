> [!DEPRECATED] THIS PAGE IS CURRENTLY HIDDEN FROM STUDENTS

# Initializing TypeScript Node Projects

> [!WARNING]
> These instructions are from an old version of the project. They are provided to help you understand the anantomy of the project. You should only follow the steps outlined in your repo's `README.md`.

There are lots of tools required to develop the project (node.js, yarn, etc). You may or may not have these tools already installed on your machine. Setting up an environment for a project is time-consuming, do not underestimate the time it will take to install the required tools and to get them to cooperate. It is your responsibility to determine what tools are missing from your machine and to install them.

The project requires a specific version of Node.js which you can download [here](https://nodejs.org/en/download). We recommend using a Node Package Manager for using different versions of node. [nvm](https://github.com/nvm-sh/nvm) is a very popular choice for both Mac and Windows machines and can be downloaded using [homebrew](https://brew.sh/) (for Mac) and using the install script written on the README (for Mac and Windows).


## Project dependencies
For this project we will use yarn, a package manager, that communicates with the npm package repository to use packages written by other developers.
A package is a library or framework that we can add to our project to make our lives easier.
For example, this project requires the use of the testing framework package Mocha.
All information regarding a project's packages can be found in its package.json file - what packages are required for this project? What version does that packages need to be?

Let's get started with adding packages to our project!
1. Run `yarn init` to create your package.json file. `yarn init` will walk you through the required parts of a package.json file. Pick a name for your project and then you may use the default options for the remaining fields (by pressing enter).
2. Add the required packages by using `yarn add <package_name>`
  - `typescript` and `@tsconfig/node18`: adds TypeScript and a base configuration we will use at a later step. Bundled with typescript is the command tsc which is used to compile TypeScript code.
  - `mocha` and `chai@4.3.10` for testing your project.
  - `fs-extra` for reading and writing files to disk.
  - `jszip`  for processing zip files.
  - `chai-as-promised` for promise assertion abstraction. 
  - Type declaration packages for packages that do not have them bundled in the base: `@types/node`, `@types/fs-extra`, `@types/mocha`, `@types/chai`, and `@types/chai-as-promised`. These are used to ensure that the TypeScript files properly compile. 
  - `ts-node` for running TypeScript files directly.
  - (Optional) `nyc` for coverage reporting.

## Implementation files
Your implementation of the logic required to satisfy the project specification lives in the src directory of your project repository. 
1. Create a src directory in the root of the project.

## Testing files
All files that test your implementation live in the test directory of your project repository.
1. Create a test directory in the root of the project.

## TypeScript
Typescript requires a TSConfig to run which you can setup using the following steps:
1. Create a new file tsconfig.json in the root of the project. 
2.Write the contents of your tsconfig.json file. We recommend using this example in the TSConfig Bases documentation. However, you will need to apply the following changes:
  - Extend node18 instead of node12
  - Have the compiler option noImplicitAny
  - Have the compiler option "outDir": "dist". This causes all of your build files to go in a separate directory called dist.

If you also configure the `include` and `exclude` options of the tsconfig, we recommend that you:
- Include the `test/` directory in addition to the `src/` directory
- Do not exclude your test files (files with a `.spec.ts` extension)

## `.gitignore`
We recommend adding a `.gitignore` file to the root of your project directory.
This file lets git know which files and folders to ignore. 
`git` will not track the changes to these files or folders. 

We recommend having the following in this file. Note, you can add to this as you see fit!
```sh
# node_modules contain the code for the dependencies that your project relies on 
node_modules/*

# IntelliJ environment files (not necessary if you aren't using IntelliJ)
.idea/*

# insightUBC project
data/*

# Build files
dist/*
```