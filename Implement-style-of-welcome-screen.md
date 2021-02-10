## Exercise

#### Setup

1. Clone the `LeapYear` repository from https://github.com/andrekovac/LeapYear if not done yet.
2. Run `git switch add-styled-components` to switch to the `add-styled-components` branch, in fact this state: https://github.com/andrekovac/LeapYear/tree/add-styled-components

#### Task

Replicate the red-ish welcome screen as seen [on these screenshots](https://github.com/andrekovac/LeapYear#welcome-screen):

```
<p align="center">
    <img alt="Welcome Screen iOS" src="https://github.com/andrekovac/LeapYear/blob/main/docs/WelcomeScreen_ios.png?raw=true" width="200" />
    <img alt="Welcome Screen Android" src="https://github.com/andrekovac/LeapYear/blob/main/docs/WelcomeScreen_android.png?raw=true" width="180" />
</p>
```

Take a look at the **Hints** section below!

##### Note

You are free to use either the default [React Native Stylesheets](https://reactnative.dev/docs/stylesheet) or [styled-components](https://styled-components.com/).

## Hints

- Start by checking out this commit if you want: `8c4a0074c7343d50936165839642754f5d5ceed5` 
- Use [a guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) to get the styling right.
  - Decide which Flexbox value to use for `justify-content`
- Look at the example code below for a reminder of the syntax.

- Example code of how to use `styled-components` (This code is completely unrelated to the task and just here to help you memorize the code syntax):

```
import React from 'react';
import styled from 'styled-components/native';

const App = () => {
  return (
    <Container>
      <HelloWorldText>Hello World!</HelloWorldText>
    </Container>
  );
}

const Container = styled.View`
  flex: 1;
  background-color: red;
  align-items: center;
  justify-content: center;
`;

const HelloWorldText = styled.Text`
  font-size: 20;
  border: solid 3px green;
`;

export default App;
```

- The `background-color` I used 😉 : `#ff0e64`

## Solution

Solution diff: https://github.com/andrekovac/LeapYear/commit/621a544d9a5e85a780e87da246b1a2f766610738