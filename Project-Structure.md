This project consists of four folders:

* `config/` - where deployment configuration options are set.
* `libs/` - contains custom Webpack plugins that we use for building.
* `src/` - where your code lives!
* `test/` - base directory for testing frameworks (**NOTE:** *Testing support is still a work-in-progress.*)

Inside the `src/` folder, we've laid out some folders to help you better organise your project:

* `lib/` - This folder is to store external third-party TypeScript code that you want compiled into your codebase. Usually you want to put project folders and/or git submodules of external TypeScript libraries for Screeps here.
* `snippets/`- This folder contains external codes that you want to save to your projects, but don't want compiled or linted. For example, you'll want to put external non-TypeScript libraries like `screeps_astar.js` to this folder.

## Sample code

This starter kit includes a bit of sample code to get you started, which follows the ideal guidelines outlined above. Feel free to build upon this as you please, but if you don't want to use them, you can remove everything from within the `src/` directory and start from scratch.

When starting from scratch, make sure a `main.ts` file exists with a `loop()` function. This is necessary in order to run the game loop.

**Source:** http://support.screeps.com/hc/en-us/articles/204825672-New-main-loop-architecture

## Sample libraries

### Logger

We've also included a sample library for detailed logging (`src/lib/logger`), with support for log levels and sourcemaps. If your code is committed to a source control (like GitHub or GitLab) it can also generate a link back to your repository with the appropriate line marked. Code has to be committed at build time and pushed to remote at run time for this to work correctly.

![Console output example](https://raw.githubusercontent.com/screepers/screeps-typescript-starter/master/console.png)

The logger works out of the box, uses default values from your runtime config (`src/config/config.ts`) and stores it to your memory. You can also change these configs directly from the Screeps console, for example:

```js
// print errors only, hide ticks and source locations
log.level = 1;
log.showSource = false;
log.showTick = false;
```

#### Notes

* At the moment, the source maps feature doesn't work in Simulation mode, since Simulation mode does a lot of evals with scripts.
* As a side effect of changing the project to webpack, the built-in URL template is no longer automatically configured. Currently it is hardcoded to work with GitHub and GitLab. If you use Bitbucket, replace `LOG_VSC_URL_TEMPLATE` on your `config.ts` with this:

```ts
export const LOG_VSC_URL_TEMPLATE = (path: string, line: string) => {
  const parts = path.split('/');
  const filename: string = parts[parts.length - 1];
  return `${LOG_VSC.repo}/src/${LOG_VSC.revision}/${path}?fileviewer=file-view-default#${filename}-${line}`;
};
```

(Thanks to crzytrane on Slack for this code sample!)