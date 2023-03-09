## Using color-mix()
I tried using an experimental feature called `color-mix`. The `color-mix()` functional notation takes two color values and returns the result of mixing them in a given colorspace by a given amount. I wanted to use this because I have a few levers, then when used, give a different element a specific color. I wanted to use the `color-mix` properties so that it would automatically mix two colours together when two levers were being used. 
```css
color-mix(in srgb, #eb5d2d 50%, #20b6b4);
```
This works fine, but doesn't work when you're trying to store the value(as shown below).
```css
--print-color: color-mix(in srgb, #eb5d2d 50%, #20b6b4);
```
So I chose to not use it, so I didn't have to throw my whole structure around.

---

## Creating a (mini) pc
I had all the controls for a control panel but thought it would be a nice addition to add some kind of pc/screen where you could interact with. 
I started with trying to get a 3D cube, see [here](https://codepen.io/ninadepina/pen/poOdLWR).
By further tweaking it, I eventually got something that looked somewhat like a pc:
![start of the pc](https://user-images.githubusercontent.com/89778503/224093230-88b24d69-143d-4718-90db-4cd30696bc9a.png)

