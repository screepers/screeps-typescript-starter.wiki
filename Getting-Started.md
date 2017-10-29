By far, the easiest and quickest way to get started with TypeScript development on Screeps is to follow @bonzaiferroni's guides on Screeps World. Go read them!

* https://screepsworld.com/2017/07/typescreeps-getting-started-with-ts-in-screeps/
* https://screepsworld.com/2017/07/typescreeps-installing-everything-you-need/

## Requirements

We'll assume you have already downloaded/cloned the starter kit.

* [Node.js](https://nodejs.org/en/) (v6.0.0+)
* [Typings](https://github.com/typings/typings)
* [Yarn](https://yarnpkg.com/en/) - Optional. You can use `npm` if you don't want to, but this is for your own sanity.

> **Why Yarn?** Yarn has a stronger dependency tree, supports lockfiles, and fixes most of the issues pre-`npm@5`. It also has a host of unique features as described on [their website](https://yarnpkg.com/en/), and is entirely compatible with `npm`.

## Installing the Modules

Run the following the command to install the required packages and TypeScript declaration files if you are using yarn:

```bash
$ yarn
```

or, for npm:

```bash
$ npm install
```

## Initial configuration

### Configuring Screeps credentials

Create a copy of `config/credentials.example.json` and rename it to `config/credentials.json`.

**WARNING:** This file contains your secret credentials. **DO NOT** commit it into your repository!

```bash
# config/credentials.json
$ cp config/credentials.example.json config/credentials.json
```

In the newly created `credentials.json` file, change the `email` and `password` properties with your Screeps credentials.  The `serverPassword`, `token`, and `gzip` options are only for private servers that support them.  If you are uploading to the public Screeps server, you should delete these fields from your credentials file.

### Changing the upload branch

Go to `config/config.dev.ts`, and you'll find the following lines:

```ts
const credentials: Credentials = require("./credentials.json");
credentials.branch = "starter";
```

Change the `credentials.branch` property you want to initially build and upload to, e.g. `"default"`. Note that due to the Screeps API limitations, you still have to create a branch with a matching name in the Screeps client by cloning an existing branch. The compiler will yell at you when you forgot to do so.

### Advanced configuration

See [[Configuration|Configuration]] for more in-depth info on configuration options.

## Running the compiler

```bash
# To compile and upload your TypeScript files on the fly in "watch mode":
$ npm start

# To compile and deploy once:
$ npm run deploy
```