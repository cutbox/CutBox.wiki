You can select multiple pasteboard items and paste them all back at once.

1. Open CutBox with <kbd>**Cmd**</kbd> + <kbd>**Shift**</kbd> + <kbd>**V**</kbd>
1. Search/Select some items with the mouse / keyboard
   - The order you select items is preserved
   - Preview will show you the paste output as you change item selection
1. Press <kbd>**Enter**</kbd> to paste what you can see in preview

Let's say you had these words in your CutBox history as separate items, copy them one by one to try this out for yourself.

| Items in CutBox History |
|-------|
| Hello |
| World |
| Foo |
| Bar |

We'll select them in this order: **Foo**, **Bar**, **Hello**, **World**.

Press <kbd>**Enter**</kbd> and CutBox will paste:

```text
Foo
Bar
Hello
World
```

Note you can use CutBox join and wrapping features to do things like:

```python
Foo, Bar, Hello, World
```

```python
("Foo", "Bar", "Hello", "World")
```

Simply put, you can paste the items in a lot of different ways.  If you exhaust the potential of join & wrap, you can always paste through Javascript or shell commands. (see: [[Javascript-support-in-CutBox]])