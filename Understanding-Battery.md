
## How Battery works

The core of Battery is the `propertyConfig`. These objects configure Battery to recognize valid class names from your Atomic CSS library and then convert them into full CSS classes. Here's an example of a `propertyConfig` for `background-color`.

```Javascript
const backgroundColor = {
  property: "background-color",
  propertyIdentifier: "bg",
  valueSeparator: "-",
  values: {
    black: "#000000",
    white: "#FFFFFF",
    transparent: "transparent"
  }
};
```

In the code example below I've written an extremely simplified version of what Battery is doing with a `propertyConfig` to generate CSS.

```Javascript
Object
  .entries(backgroundColor.values)
  .forEach(([valueIdentifier, value]) => {
    const {
      propertyIdentifier,
      valueSeparator,
      property
    } = backgroundColor;

    const className = `${propertyIdentifier}${valueSeparator}${valueIdentifier}`;
    const cssClass = `.${className} { ${property}: ${value} }`;
    console.log(cssClass);
});
```

Output

```CSS
.bg-black { background-color: #000000 }
.bg-white { background-color: #FFFFFF }
.bg-transparent { background-color: transparent }
```

## More examples

There are several other properties in our library that use colors. Below we'll create `propertyConfigs` for each of them so we can access those same color values for the `color` and `fill` CSS properties as well.

```Javascript
const textColor = {
  property: "color",
  propertyIdentifier: "text",
  valueSeparator: "-",
  values: {
    black: "#000000",
    white: "#FFFFFF",
    transparent: "transparent"
  }
};
```

```Javascript
const fillColor = {
  property: "fill",
  propertyIdentifier: "fill",
  valueSeparator: "-",
  values: {
    black: "#000000",
    white: "#FFFFFF",
    transparent: "transparent"
  }
};
```

With these `propertyConfigs` Battery can now recognize and generate the following classes:

```CSS
.bg-black { background-color: #000000 }
.bg-white { background-color: #FFFFFF }
.bg-transparent { background-color: transparent }

.text-black { color: #000000 }
.text-white { color: #FFFFFF }
.text-transparent { color: transparent }

.fill-black { fill: #000000 }
.fill-white { fill: #FFFFFF }
.fill-transparent { fill: transparent }
```
