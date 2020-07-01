# Input support

With the code below you can check which input types are supported by the browser. This code is from Peter Paul Koch. Eventually we didn't end up using this code.

```js
/* Source: https://quirksmode.org/html5/inputs/tests/inputs_js.html */
function supportsType(input) {
  var desiredType = input.getAttribute('type');
  var supported = false;
  if (input.type === desiredType) {
    supported = true;
  }
  input.value = 'Hello world';
  var helloWorldAccepted = input.value === 'Hello world';
  switch (desiredType) {
    case 'email':
    case 'url':
      if (!input.validationMessage) {
        supported = false;
      }
      break;
    case 'color':
    case 'date':
    case 'datetime':
    case 'month':
    case 'time':
    case 'week':
      if (helloWorldAccepted) {
        supported = false;
      }
      break;
  }
  return supported;
}
```
