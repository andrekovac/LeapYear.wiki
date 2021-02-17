## Online Development with Expo Snack

1. Go to <https://snack.expo.io/@andrusch/simple-app>.
2. In `App.tsx`, change the `backgroundColor` to some nice red (for example `#ff0e64`). 
3. Change the text to your favorite food.
4. Remove the following code:

  ```
  <Card>
    <AssetExample />
  </Card>
  ```

5. Make a screenshot of your App screen and share it in the Chat to show your creativity to the other participants.

## Local Development

Open the terminal and create and start your workshop project.

1. `expo init LeapYear`
2. Choose `blank typescript`
3. `cd LeapYear`
4. `yarn start` (if you use `npm`, run `npm install` first (because `yarn` is the default package manager for expo) and then `npm start`) --> A browser window with Expo Developer Tools should open.

5. View the app on your own **smartphone** by scanning the QR Code you can see in the browser (pay attention to the notes below in case issues arise).
6. Try to view the app on your iOS/Android Simulator

  - **OSX**: Inside the console window in which the packager runs, hit `?`. You will see that hitting `i` will open the iOS Simulator and hitting `a` will open the Android Emulator. In each case the default emulator will open. Hit `shift + i` or `shift + a` to pick a particular emulator.
  
  - **Windows**: First start the Emulator via Android Studio + AVD Manager **before** hitting `a` to build and launch the app on the Android emulator. In case issues arise try to create a new emulator in the AVD Manager.

You should see something similar to this on your screen:

<p align="center">
    <img alt="Welcome Screen iOS" src="https://github.com/andrekovac/LeapYear/blob/main/docs/InitialScreen.png?raw=true" width="200" />
</p>

### Adaptations

7. Open `App.tsx` and change the `backgroundColor` to some nice red (for example `#ff0e64`). 
8. Change the text to your favorite food.
9. Make a screenshot of your App screen and share it in the Chat to show your creativity to the other participants.


## Open the developer menu

Open the developer menu and reload the app:

- Physical Device: Shake your phone
- iOS Simulator: Press `Cmd + d`
- Android Simulator: Press `Cmd + m` (`Ctrl + m` on Windows)


## Troubleshooting

#### QR Code scanning issues:

In case you can't view the app after scanning the QR Code, in the Expo Developer Tools Window in your browser, change the connection from `Lan` to `Tunnel` (this internally uses the tool [ngrok](https://github.com/inconshreveable/ngrok))

#### Troubleshooting when trying to run the app:

##### Windows user

If nothing else works, build the app for the web by hitting `w` inside the browser window with the packager.

##### Android

**Problem**: `a` or `shift + a` has no effect. Android Emulator should open but does not.
**Solutions**: Try out the following solutions

a) Start Emulator via Android Studio + AVD Manager **before** hitting `a` to build app on the Android emulator.
b) Create a new emulator in the AVD Manager (pick a more modern Android phone model).

##### Android or iOS

**Problem**: App is stuck or doesn't update anymore.

**Solutions (try each in the following order)**: 

a) Restart packager
b) Kill app.
c) Restart simulator/emulator
d) Restart computer (This actually resolved some very odd problems for me! For example make sure to have enough free RAM 😅). In general: The weirder the error, the more unobvious (but simpler) the solution.