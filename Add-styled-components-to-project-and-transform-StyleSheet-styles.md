## Exercise

Start with a blank Expo typescript project.

#### Note on solutions

- In case you want to check out the solutions of exercises locally you can clone this repository: https://github.com/andrekovac/LeapYear
- The `Bonus` sections of some exercises will contain links to solution diffs and branches which you can use as a starting point for exercises.

#### Follow these steps:

0. Get the [VSCode styled-components extension](https://marketplace.visualstudio.com/items?itemName=jpoissonnier.vscode-styled-components) for syntax highlighting and code completion.

    Install it from within VSCode by searching for `styled-components` in the extensions tab.

1. Add `styled-components` dependency and types for it by running the following two commands.

   ```bash
   yarn add styled-components
   ```

2. Add `import styled from 'styled-components'` to `App.tsx`
3. Do you see a Typescript error on that line? When hovering over it, it should recommend you what to do, i.e. to run `yarn add @types/styled-components`.

   Rather run `yarn add --dev @types/styled-components @types/styled-components-react-native` to add it to dev dependencies instead of normal dependencies.

4. Change the import to `import styled from 'styled-components/native` inside `App.tsx`
5. Refactor the file to use `styled-components` instead of the React Native StyleSheet
6. You will have to restart the metro bundler so it picks up the new dependency (Cancel the current bundler with `Ctrl + C` in the shell window in which it is running. 
7. Translate the styles to CSS by creating a styled-component `Container` instead of using the React Native StyleSheet

## Hints

### Syntax reminders

1. 

```ts
const Container = styled.View`
  // Add css styles here...
`;
```

2. 

Change the following line

```ts
<View style={styles.container}>
```

to 


```ts
<Container>
```

and don't forget to also rename the closing TSX statement.

### Other hints

Install dependencies with `expo install` instead of `yarn add`. This makes sure the downloaded versions are compatible with your Expo version.

## Solution

Solution diff: https://github.com/andrekovac/LeapYear/commit/8c4a0074c7343d50936165839642754f5d5ceed5