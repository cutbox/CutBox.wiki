# Pasting through Javascript

CutBox will allow you to send your paste through Javascript functions before it's pasted back to text.

## How do I paste through Javascript?

To send your paste through javascript, select one or more item(s) in
CutBox and press **Cmd** + **Enter**

## Add functions to `~/.cutbox.js`

Cutbox will read this file when it starts up.

See an example and `~/cutbox.js` here... [[Javascript Examples]]

(You can **Reload Javascript** in the CutBox's
Javascript preferences.)

CutBox will look for functions in an array called (`cutboxFunctions`).

See below:

```javascript
var joining = items => items.map(e => e )
                            .join(items.length > 0 ? "\n" : "")

// After function definitions...

var cutboxFunctions = [
  {
    name: "Join", // Names should be unique (if not the first named fn will win.)
    fn: joining // You can use any function defined in .cutbox.js
  },
  {
    name: "Join spaced",
    fn: i => i.join(" ") // You can define functions inline
  },
]
```

## Defining functions

CutBox expects your javascript functions to...

- accept a single argument, an array of strings `[String]`
- and return a string `-> String`

Here's a simple example of such a function in Javascript ES6:

```javascript
var fn = items => items.join()
```

`fn` reads items and joins them into a single string.

## Some examples

CutBox will let you do anything you want with the text it's about to
paste.

*Here's a few examples:*

Squeeze text to just one space between words.

```js
var squeeze = items => items.map(s => s.replace(/\s+/g, ' ')
                            .join(items.length > 0 ? "\n" : "")
```

Turn this:

```
My    example text   has    too    many      spaces
```

into this...

```
My example text has too many spaces
```

Quote selected items

```js
var  = items => items.map(s => `"${s}"`)
                     .join(items.length > 0 ? "\n" : "")
```

Turn this:

```
My text
```

into this...

```
"My text"
```

or turn this:

```
My selected item
Another one
etc
```

into this...

```
"My selected item"
"Another one"
"etc"
```

Quote and comma separate:

```js
var  = items => (items.map(s => `"${s}"`))
                      .join(items.length > 0 ? ", " : "")
```

turn this:

```
My selected item
Another one
etc
```

into this...

```
"My selected item", "Another one", "etc"
```
