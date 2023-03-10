## 🎙️Guest speaker: Kilian Valkhof
Kilian talked and showed a lot about (new) CSS (and a few HTML) features. These are the ones I didn't know:

### Outline
Never set your outline to none, this may create the desired result but gives accessibility issues for people who are depended on it.
```css
/* don't */
outline: none;
/* do */
outline-color: transparent;
```

### Search between options
In plain CSS you can create a searching area for different options.
```html
<input list="framework" />
<datalist  id="framework">
    <option></option>
    /* more options here */
</datalist>
```

### Color-picker (allows to pick color over whole screen)
```html
<input type=‘color’ />
```

### Automatically change input darkmode
```css
input {
    color-scheme: dark;
}
```

### Always scroll smoothly in page with anchor tag
```css
html {
    scroll-behavior: smooth;
}

/* the better way to do it */
@media
    (
        prefers-reduced-motion:
            no-preference
    ){
        html {
            scroll-behavior: smooth;
        }
}
```

### Browser decides when image should be loaded
```html
<img src=“” loading=“lazy” alt=“” />
```

### Force downloads
```html
<a href=“” download></a>
```

### Grid layout with different height
```css
grid-template-rows: masonry;
```

---

## 🎙️Guest speaker: Manuel
Manuel showed a few of his favourite (new) CSS features:

### RGB without commas
```css
/* what it is now */
background-color: rgb(255, 0, 0);
/* what it's going to be */
background-color: rgb(255 0 0);
```

### Container queries
Container queries are media queries but instead for the whole viewport, for different elements.

### Font-palette and base-palette
The `font-palette` property brings the power to override the default color scheme of a typeface and apply your own. Some font designers have included alternative palettes inside the font. You can select from these different color schemes using `base-palette` in CSS.
See a CodePen [here](https://codepen.io/cssgrid/pen/BaYKdeM)
