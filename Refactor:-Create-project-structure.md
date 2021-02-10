## Exercise

Refactor the app to create a new more scalable project structure.

#### Setup

1. Clone the `LeapYear` project from https://github.com/andrekovac/LeapYear if not done yet.
2. Run `git switch separated-homescreen` to switch to the `separated-homescreen` branch, in fact this state: https://github.com/andrekovac/LeapYear/tree/separated-homescreen
3. Take a look a the two new files `screens/HomeScreen.tsx` and `screens/Text.tsx` and observe how `App.tsx` changed.

#### Task 1: StartButton Component

1. Create the file `components/StartButton.tsx` (you might have to create the new folders).
2. Inside it create the backbone of a basic React Functional Component, in fact:

	```tsx
	import React from "react";
  
	const StartButton = () => {
      return (
          <>
          </>
      );
	}

	export default StartButton;
	```

3. Move the code of the StartButton into this file (replacing the above dummy code).
4. Import and use that component inside the `App` function.

#### Task 2: Welcome Screen

1. Create the file `screens/WelcomeScreen.tsx`
2. Move the relevant code of the redish Welcome screen there and make it a default export
3. Use that component inside `App.tsx`

## Solution

App state of solution: https://github.com/andrekovac/LeapYear/tree/startButton-and-welcome-screen