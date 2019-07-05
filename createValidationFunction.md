A function that takes a validation function and returns a validator object that maintains internal state on the validation status and exposes a pass and fail callback method.

E.G.
```
const hasValue = value => !!value;

const validator = createValidationFunction(hasValue);

validator(true)
.pass(({ didValidate, value }) => {
  console.log(`Success! Validation passed! didValidate: ${didValidate}, value: ${value}`);
})
.fail(({ didValidate, value }) => {
  console.log(`Fail! validation failed! didValidate: ${didValidate}, value: ${value}`);
})
// logs "Success! Validation passed! didValidate: true, value: true"
```

Params:
 - `validator: function` - the function to be called on the value being passed
 
Returns: A function