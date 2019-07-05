A function that takes functions as arguments and also returns a function. The returned function when called will pass its argument to all of the functions passed to callAll and return an array of results.

E.G.
```
const addOne = (x) => x + 1;
const subtractOne = (x) => x - 1;
const double = (x) => x * 2;

const doCalculations = callAll(
  addOne,
  subtractOne, 
  double,
);

const results = doCalculations(2); // [3,1,4]
```

This function is very useful for when you want to fire off many side effects in one call.