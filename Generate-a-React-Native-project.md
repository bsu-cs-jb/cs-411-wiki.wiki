Open a command prompt and execute:

```bash
npx create-expo-app -t expo-template-blank-typescript Lab1
```

`npx` is a tool installed with Node.js that will execute a command from a node package. Node packages are maintained and installed by [npm](https://www.npmjs.com/), the Node Package Manager. When a developer creates a package, they can upload it to [https://www.npmjs.com/](https://www.npmjs.com/) and make it available for other developers to use. All of the Node tools and libraries that we will use to develop React Native are published as packages on npm. `npx` is useful because it allows us to execute packages without needing to first download and install them.

This command will create a new directory called `Lab1` in the current folder. This folder will be setup to run an Expo project using TypeScript. The folder will contain the following files:

- `app.json` - configures the expo app
- `App.tsx` - TypeScript code for the main App component
- `assets/` - project assets such as images and icons
- `babel.config.js` - babel configuration for compiling JavaScript
- `node_modules/` - installed node module (package) dependencies
- `package-lock.json` - contains "locked" versions of all installed packages
- `package.json` - configures this node package and its dependencies
- `tsconfig.json` - TypeScript compiler configuration






