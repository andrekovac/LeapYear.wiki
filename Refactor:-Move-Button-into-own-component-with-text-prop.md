## Exercise

#### Setup

1. Clone the `LeapYear` repository from https://github.com/andrekovac/LeapYear if not done yet.
2. Run `git switch interactive-button` to switch to the `interactive-button` branch, in fact this state: https://github.com/andrekovac/LeapYear/tree/interactive-button

#### Task

Move Button into own component with `text` prop. Define the new component inside `App.tsx`. Don't create a new file for it.

##### You can use these step-by-step instructions if you want:

1. Create a new component `StartButton` (as a function within `App.tsx`) which renders the Button.
2. `StartButton` has one prop `text` which will hold the text to display.
3. Use the `StartButton` component inside the `App` component by using JSX.

## Hint

- Example code of how to create a new component which uses `props` (including a type for the props). This code is completely unrelated to the task and just here to help you memorize the code syntax:

```
type StyledTextProps = {
	content: string,
}

const StyledText = (props: StyledTextProps) => (
  <Text style={{
    fontWeight: 'bold',
    fontSize: 22,
  }}>{props.content}</Text>
);
```

## Solution

Solution diff: https://github.com/andrekovac/LeapYear/commit/cf576b344aa6ce3fe425e0bb1155bb377f31392a