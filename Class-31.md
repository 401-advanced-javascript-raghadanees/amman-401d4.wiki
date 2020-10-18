# Hooks API

## Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes. (We don’t recommend rewriting your existing components overnight but you can start using Hooks in the new ones if you’d like.)

React provides a few built-in Hooks like useState. You can also create your own Hooks to reuse stateful behavior between different components. We’ll look at the built-in Hooks first.

## Why Hooks?
*components and top-down data flow help us organize a large UI into small, independent, reusable pieces. However, we often can’t break complex components down any further because the logic is stateful and can’t be extracted to a function or another component.*
Hooks let us organize the logic inside a component into reusable isolated units.
*Hooks apply the React philosophy (explicit data flow and composition) inside a component, rather than just between the components.*
![image](https://miro.medium.com/max/684/1*R-oovJm4IQBLDjZy6DvbBg.png)

## APIs for the built-in Hooks in React.
Basic Hooks

useState
useEffect
useContext

Additional Hooks

useReducer
useCallback
useMemo
useRef
useImperativeHandle
useLayoutEffect
useDebugValue
