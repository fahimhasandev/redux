# bun-react-tailwind-template

To install dependencies:

```bash
bun install
```

To start a development server:

```bash
bun dev
```

To run for production:

```bash
bun start
```

This project was created using `bun init` in bun v1.2.10. [Bun](https://bun.sh) is a fast all-in-one JavaScript runtime.

## Step to make Redux

1. make store & add reducer in store

2. wrap <Provider > in main.ts & pass store

3. create slice and give 3 things in the slice (name, initialState, reducer)

4. connect the slice to store (export default sliceName.reducer)

5. in slice file, add function inside reducers -- must return plain object
6. first parameter will have the access to parameter of initialstate
7. To access the reducer function, export cosnt {} = sliceName.actions

8. call useDispatch in the view part dispatch(increment())..Need to call the action function
9. 9. How to get access of state in Components --useSelector() hook.
      const counter = useSelector((state) => state.counter)
10. action.payload -> when we send action, action is object, when we click something, it wil create object...and it has 2 parts
    {type, payload}
11. when we pass data into onclick function, we need use arrow function and then call

```
<button onClick={() => handleIncrement(3)}>Increment</Button>
```

Function inside the reducer are cosidered as _ action _
