```haskell
#{SubType} :: (...*) -> EnumTag 
```

Calling the `EnumType` constructor will return an object with the EnumTag(SubType) constructors.

```js
// Type :: EnumType
const Type = EnumType([ 'SubType1', 'SubType2' ]);

// a, b :: EnumTag
const a = Type.SubType1();
const b = Type.SubType2();
```

### API

#### `#is`
Check if the passed SubType is equivalent to this one

```js
const a = Type.SubType1();
```

