## Redux - Asynchronous Actions

![image](https://miro.medium.com/max/638/1*gzSOKTC2V-mQhAJ-fc0qIA.jpeg)

When we call an asynchronous API, there are three crucial states in time: the state before we start the call, the state between the moment a call start and the moment an answer received, and the state after we receive the answer.
STATE(before call) →STATE(during call) →STATE(answer received)

Each of these three states usually will be obtained by dispatching normal actions that will be processed by reducers synchronously. Generally for any API request you’ll want to dispatch at least two different kinds of actions:
- An action informing the reducers that the request began
The reducers may handle this action by toggling a Loading flag in the state. This way the UI knows it's time to show a spinner or in my App I just show “Loading…” .
- An action informing the reducers that the request finished successfully.
The reducers may handle this action by merging the new data into the state they manage and resetting Loading. The UI would hide the spinner, and display the fetched data.

Without middleware, Redux store only supports synchronous data flow. Thus, without any middleware, our action creator function must return plain object only , but with Thunk Middleware we can write action creator functions that returns functions. If Redux Thunk middleware is enabled, any time you attempt to dispatch a function instead of an action object, the middleware will call that function with dispatch method itself as the first argument.

### Redux Thunk is middleware for Redux. It basically allows us to return function instead of objects as an action.

