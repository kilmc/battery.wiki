# More plugins

Let's take a look at another set of properties that take similar values. Specifically properties to use length units like `px`, `em`, `%`, `vh` and `vw`.

```Javascript
const width = {
  property: 'width',
  propertyIdentifier: 'w',
  values: {
    '10p': '10%',
    '25p': '25%',
    '50p': '50%',
    '75p': '75%',
    '100p': '100%',
    '1x': '0.5rem',
    '2x': '1rem',
    '3x': '1.5rem',
    '4x': '2rem',
  }
}
```

Below is a small sample of the classes that Battery will be able to recognize now that the `width` `propertyConfig` has been setup.

```Javascript
const input = ['w10p','w50p','w2x','w4x']
```

```scss
.w10p {
  width: 10%;
}
.w50p {
  width: 50%;
}
.w2x {
  width: 1rem;
}
.w4x {
  width: 2rem;
}
```

While this is a valid way to use Battery, like with the previous color example, there are pretty obvious benefits to using a `plugin` to DRY this up and make things a little more flexible. Let's write our first `plugin` that uses `modifiers`.

## Your first modifier

```Javascript
const lengthUnitPlugin = {
  type: 'pattern',
  name: 'lengthUnit',
  valueIdentifier: /\d+/,
  modifiers: [
    {
      name: 'percent',
      identifier: 'p',
      modifierFn: (value) => `${value}%`,
    },
    {
      name: 'spacer',
      identifier: 'x',
      modifierFn: (value) => `${parseInt(value)* 0.5}rem`,
    },
  ]
}
```

Modifiers are a very powerful feature of plugins. They allow us to transform `valueIdentifiers` on the class name into CSS values.

In the case of converting `w100p` to CSS, Battery knows the following pieces of information:

- `w` is the identifier for the css property `width`
- `width` uses the `lengthUnit` plugin
- The value `100` matches the `/\d+/` regex fom the `lengthUnit` plugin
- The `p` matches the `percent` modifier

With all that information, Battery will pass the value `100` to the modifier function associated with `percent` and the css value `100%` will be generated. That gets coupled with the property `width` and the final output becomes.

```CSS
.w100p { width: 100% }
```
