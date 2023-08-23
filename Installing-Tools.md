## Introduction

For this course, we will be using the [Expo](https://expo.dev/) tool to generate and execute a React Native application. Expo supports two modes of deploying an application to a mobile device. [Expo Go](https://docs.expo.dev/get-started/expo-go/) is a mobile application that allows you to test your React Native apps on Android and iOS. Expo Go is a mobile application that you will need to install on your device. (If you use Expo to debug on a simulator, Expo Go will be installed automatically).

You will need to install the following tools on your laptop.

- [Node.js](https://nodejs.org/en)
- [git](https://git-scm.com/)
- [watchman](https://facebook.github.io/watchman/docs/install#buildinstall) (for macOS and Linux)

You may install Expo Go on your mobile device for testing:

- [Expo Go on the Android Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent)
- [Expo Go on the iOS App Store](https://apps.apple.com/app/expo-go/id982107779)

I have included a basic set of instructions here, but there are more detailed and up-to-date instructions available online. These two guides are the best references if you have any trouble.

- [React Native: Setting up the development environment](https://reactnative.dev/docs/environment-setup)
  - The "Expo Go Quickstart" is what you should follow, however it leaves out the step of installing node.js. If you click on the option for "React Native CLI Quickstart" you will find further details for each platform and target OS. When using Expo Go, you will only need to install Node.js. You can skip the other steps.
- [Expo: Installation](https://docs.expo.dev/get-started/installation/)

## Install Node.js LTS release

Install the LTS release of Node.js. "LTS" stands for "long-term support" and is the most stable version of Node to use for development purposes. For this course, you should download and install version 18.17.1.

1. Open the [Node.js website](https://nodejs.org/en)
2. You should see the correct LTS version for your OS on the left.
3. Click it to download and then install.
4. If you need a different version (unlikely) open [Other Downloads](https://nodejs.org/en/download) and find the correct version.

### Other options for installing Node.js

- macOS
  - Install [homebrew](https://brew.sh/) then `brew install node`
  - Use [nvm](https://github.com/nvm-sh/nvm) or [n](https://github.com/tj/n) to manage multiple node versions
- Windows
  - Install Node by using [Chocolatey](https://chocolatey.org/) to manage your packages.
  - Use [nvm-windows](https://github.com/coreybutler/nvm-windows) to manage multiple node versions
- Linux
  - Install using your system [package manager](https://nodejs.org/en/download/package-manager)

Next [[Generate a React Native project]]


## Tools to Install

- [React Native Expo Installation Guide](https://reactnative.dev/docs/environment-setup)
  - Full guide to setting up React Native
- [Expo Installation Guide](https://docs.expo.dev/get-started/installation/)
  - Guide to installing and setting up Expo, from the Expo docs
  - essentially the same as previous but not as clear on every step

### Testing React Native app in `web`

If you run `expo start web` (`yarn web`) you will get an error and a list of instructions that are incorrect. These instructions tell you to install `@expo/webpack-config`, but the latest version of expo `49` uses Metro instead of webpack for bundling JavaScript. These are the incorrect instructions:

```
It looks like you're trying to use web support but don't have the required dependencies installed.

Please install react-native-web@~0.19.6, react-dom@18.2.0, @expo/webpack-config by running:

npx expo install react-native-web@~0.19.6 react-dom@18.2.0 @expo/webpack-config

If you're not using web, please ensure you remove the "web" string from the platforms array in the project Expo config.
```

The solution is to edit `app.json` and add `"bundler": "metro"` in the `web` section. After editing the JSON it should look like this:

```json
    "web": {
      "bundler": "metro",
      "favicon": "./assets/favicon.png"
    }
```

You will still need to install the other two mentioned packages:

```bash
npx expo install react-native-web@~0.19.6 react-dom@18.2.0
```

OR

```bash
yarn add react-native-web@~0.19.6 react-dom@18.2.0
```


## Other helpful documentation

- `yarn` is a package manager for node.js
  - [yarn docs](https://yarnpkg.com/getting-started)
  - [yarn CLI reference](https://yarnpkg.com/cli)
- `npm` is another package manager for node.js
  - [npm docs](https://docs.npmjs.com/about-npm)
  - [npm CLI reference](https://docs.npmjs.com/cli/v9/commands)
- `Metro` JavaScript bundler for React Native
  - [Metro](https://facebook.github.io/metro/)
