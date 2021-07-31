# Info for Future Maintainers and Contributors

For the sake of future maintainers and contributors to this project, this is intended as an explanation of certain aspects of the implementation of truth trees in Rudolf.

## State Management with Immer-Reducer

This project uses [React's useReducer hook for state management](https://reactjs.org/docs/hooks-reference.html#usereducer). In addition, we use [immer-reducer](https://github.com/esamattis/immer-reducer) to define the reducer function. See the [Immer docs](https://immerjs.github.io/immer/) for an explanation of `Immer`.

The general idea is that React works best if you use pure functions and treat data structures as immutable, but this can result in ugly or indirect code in JavaScript. Immer gets around this by letting you create pure functions by wrapping an imperative function which mutates a draft copy of the input state. Along similar lines, `immer-reducer` creates a pure reducer function to pass to our `useReducer` hook by defining a JavaScript class.

Adopting Immer was particularly helpful in simplifying the process of making updates to nodes which are deep in the tree.

## Internal representation of trees

TODO

## Adapting Truth-Tree style proofs for Sequent proof-checker

TODO

