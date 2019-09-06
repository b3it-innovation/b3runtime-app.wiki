## Kanban Board
Before engaging in any development processes, begin by visiting the [Kanban Board](https://github.com/b3it-innovation/b3runtime-app/projects/1) and check if the Backlog consists of any tasks that you can start working on. If the Backlog happens to be empty, or if you feel like there is a task missing, feel free to create a new issue and add it to the Backlog.

When developing, make sure to assign yourself to the issue related to the work you are about to commence.

## Documentation
As you develop new features, fix bugs or perhaps add a new tool - strive to always add/update the documentation to make it easier for those who will continue the work in the future :)

## Ionic Framework

The app is built using [Ionic](https://ionicframework.com). Most information on how to use the framework and any plugins, can be found in the documentation found on their page.

When you develop, you may take advantage of the built-in components: [Component Documentation](https://ionicframework.com/docs/components).

### Running the app

#### In the browser

To run the app in the browser, simply run the following command in the root folder

```bash
$ ionic serve
```

This will have the app running while you develop. You can find more information on how you can run the app using the [Ionic Documentation](https://ionicframework.com/docs)

You can also attempt to run the app in the browser with cordova using
```bash
$ ionic cordova run browser
```
This might require you to fetch some extra packages using the terminal (it will prompt you so in that case).

#### On Android / iOS

The easy way of testing the app is using the Ionic DevApp which is available on [Google Play Store](https://play.google.com/store/apps/details?id=io.ionic.devapp&hl=en) and [AppStore](https://apps.apple.com/us/app/ionic-devapp/id1233447133?ls=1). After you have installed the DevApp on your device, you will first need to create an account at Ionic (or login if you already have one) and then make sure that your device is on the same network as the computer you are developing on.

The run the following command to start the app:

```bash
$ ionic serve --devapp
```

This will enable you to connect to the project using the DevApp.

NOTE: In some cases the Ionic DevApp might not connect to the project automatically, then you will need to click *Enter address manually* and input the ip outputted in the terminal after spinning up the project.

Also, some functions might or might not be accessable without building and compiling the app. More info on how to do that can be found in the Ionic Documentation: [iOS](https://ionicframework.com/docs/installation/ios) | [Android](https://ionicframework.com/docs/installation/android)