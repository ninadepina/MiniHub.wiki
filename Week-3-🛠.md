## Radar
One of the first things I thought when I chose the control panel, was that I wanted to do something with a radar. I knew I could create a radar looking shape by stacking elements with different shapes en borders on top of each other to create my desired radar, but as I learned last week, you could also use a `background` or `background-image` for that. One of my teachers (Sanne) had made a radar with one `background-image` property himself, but I didn't like the amount of vertical and horizontal lines. I took his `repeating-radial-gradient` and added my own `linear-gradients` to create my desired radar:
```css
[data-name='radar'] > div {
    width: 80px;
    aspect-ratio: 1;
    box-sizing: content-box;
    background-image:
	/* mask */ 
        radial-gradient(
		closest-side,
		transparent 100%,
		#222630 calc(100% + 0.5px)
	),
	/* woosh */
	conic-gradient(
		from var(--radar-angle, 0deg),
		transparent,
		hsl(15 83% var(--l)) 119.8deg,
		transparent 120.2deg
	),
	/* vertical line */
	linear-gradient(
		to bottom,
		transparent calc(50% - 0.5px),
		hsl(15 83% var(--l)),
		transparent calc(50% + 0.5px)
	),
	/* horizontal line */
	linear-gradient(
		to right,
		transparent calc(50% - 0.5px),
		hsl(15 83% var(--l)),
		transparent calc(50% + 0.5px)
	),
	/* circles */
	repeating-radial-gradient(
		closest-side,
		hsl(15 83% var(--l)) 0 0.2px,
		transparent 0.3px calc(20% - 0.3px),
		hsl(15 83% var(--l)) calc(20% - 0.2px) 20%
	);
}
```

In the above code snippet, the hsl value contains a variable (`var(--l)`), this is there so I can later manipulation the lightness of the color using a slider.

---

## Slider
Now for the only part we were allowed to use a script, the slider. Because it's currently not possible to read the value from a slider only using html/css, this little script was allowed. As shortly mentioned with the Radar, I used it to change the color of the radar. The script gets the value of the slider and puts it in the `<head>`. If you're interested in how it works you can find the [javascript file here](https://github.com/ninadepina/css-to-the-rescue-2223/blob/main/controlpanel/slider.js) and this dropdown contains my css that goes with it:
<details>
<summary>css for range slider</summary>
```css
body {
    --l: var(--s1-x);
}
[data-s1-x='0'] + body {
    --s1-x: 100%;
}
[data-s1-x='1'] + body {
    --s1-x: 95.5%;
}
[data-s1-x='2'] + body {
    --s1-x: 91%;
}
[data-s1-x='3'] + body {
    --s1-x: 86.5%;
}
[data-s1-x='4'] + body {
    --s1-x: 82%;
}
[data-s1-x='5'] + body {
    --s1-x: 77.5%;
}
[data-s1-x='6'] + body {
    --s1-x: 73%;
}
[data-s1-x='7'] + body {
    --s1-x: 68.5%;
}
[data-s1-x='8'] + body {
    --s1-x: 64%;
}
[data-s1-x='9'] + body {
    --s1-x: 59.5%;
}
[data-s1-x='10'] + body {
    --s1-x: 55%;
}
```
</details>


---

## Review
Points of attention:
- Letting multiple elements interact with each other
- Adding more elements
