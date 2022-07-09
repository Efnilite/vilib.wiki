Colouring text using my plugins is pretty easy. You can use two methods.

---

### Using tags
* You can use tags to create colours which are easily readable. `<green>` will give you light green, `<dark_green>` will give you dark green, etc. [Click here](https://github.com/Efnilite/vilib/blob/master/src/main/java/dev/efnilite/vilib/chat/ChatColour.java#L15) to visit the full list.
* This also works for the formatting options (`<bold>`, `<reset>`, etc). [Click here](https://github.com/Efnilite/vilib/blob/master/src/main/java/dev/efnilite/vilib/chat/ChatFormat.java#L15) to visit the full list.
* These also support hex colours (`<#abcdef>`).
* Tags also support extra features, like gradients. Use gradients like this: `<gradient:#aaaaaa>This is gradient text</gradient:#bbbbbb>`. Currently, they don't support formatting (bold or extra colours) inside them.

---

### Using &
* You can also use the regular formatting codes for colouring. Example: `&a&bGreen bold text!&r -- &cRed text`
