Get the attribute for any given property. Recursively calls itself after every frame print if element is not mounted on dom.

e.g
```
const elementWidth = calculateElementAttr("MY_ELEMENT", "width");
```

Params:
 - `id: String` : the id of the element you wish to query
 - `attribute: String` : the name of the property of the element you wish to query