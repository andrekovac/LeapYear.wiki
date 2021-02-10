## Exercise

#### Setup (required)

1. Clone the `LeapYear` project from https://github.com/andrekovac/LeapYear if not done yet.
2. Run `git switch conditional-rendering` to switch to the `conditional-rendering` branch, in fact this state: https://github.com/andrekovac/LeapYear/tree/conditional-rendering

#### Task

**Note**: `App.tsx` changed a little bit as compared to the result of the previous exercise. For this exercise you can also just look at `App.tsx` in the browser: https://github.com/andrekovac/LeapYear/blob/conditional-rendering/App.tsx

Get into groups of 2-3 people and take 5-10 minutes to discuss the code. Thereby discuss the following questions:

1. `useState` is a so-called React hook. Without understanding its exact usage at this point, what is its purpose here? In fact, which role does the `hasPressedButton` variable play? - We'll talk about hooks in more detail later in the course.
2. Why did I write `import { Button as NativeButton } from "react-native";` at the top and not just `import { Button } from "react-native";`?
3. Props are passed down to the `StartButton` component from the `App` component. In which line does that happen?
4. What do you think happens in line **61**, in fact in line

	```
	font-size: ${(props) => (props.size ? `${props.size}px` : "30px")};`?
	```
  
5. What is object destructuring and where in the file does it occur?

We'll discuss the points and any other questions you may have together right afterwards.

## 