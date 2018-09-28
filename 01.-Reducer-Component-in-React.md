
### Usage
```js
import reducerComponent from 'enum-fp/reducerComponent';
reducerComponent({ state, reducer })(Component);
```

### API

```haskell
type Config = { state: State, reducer: State -> State }
reducerComponent :: Config -> Component -> Component
```

The passed component will receive the following additional props
* `state`
The current state of the component
```haskell
state :: State
```

* `dispatch`
Dispatch an action. This calls the reducer and sets the next state of the application.
```haskell
dispatch :: SubType -> ()
```


### Example usage

```jsx
import EnumType from 'enum-fp';
import reducerComponent from 'enum-fp/reducerComponent';

import './styles.css';

const Action = EnumType({
  Increment: ['by'],
  Decrement: ['by'],
});

const state = { count: 0 };

const reducer = Action.caseOf({
  Increment: by => ({ count }) => ({ count: count + by }),
  Decrement: by => reducer(Action.Increment(-by)),
});

const CounterComponent = reducerComponent({ state, reducer })(
  ({ state: { count }, dispatch }) => (
    <div>
      <div>{count}</div>
      <button onClick={() => dispatch(Action.Decrement(1))}>Decrement</button>
      <button onClick={() => dispatch(Action.Increment(1))}>Increment</button>
    </div>
  ),
);
```
