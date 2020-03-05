* Live reload in the iOS simulator
```
ionic cordova run ios -l
```
* 3 ways to debug Ionic apps on iOS
  * Debug using Safari. This is good for debugging a hybrid app, but cannot tell you output related to native plugins. See [here](http://webdesign.tutsplus.com/articles/quick-tip-using-web-inspector-to-debug-mobile-safari--webdesign-8787)
  * Open the project and build to device in Xcode. This shows the output of the entire device. See [here](http://cordova.apache.org/docs/en/3.5.0/guide_platforms_ios_index.md.html#iOS%20Platform%20Guide)
  * Debug with Ionic CLI. Using ionic run ios -l -c -s with the flags will use live reload and print the logs to the console. See [here](http://ionicframework.com/blog/live-reload-all-things-ionic-cli/)