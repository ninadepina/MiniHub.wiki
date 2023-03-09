This week I started with the final assignment. I had done some research and came across some concepts/designs I liked:
![ideas](https://user-images.githubusercontent.com/89778503/224000456-598dfebd-3de2-4773-82f2-e55bd074a557.png)

Some first sketches I made based on the above designs:
![sketch1](https://user-images.githubusercontent.com/89778503/224006154-c45076ff-e7dc-4add-991b-48fade8a50b5.png)
![sketch2](https://user-images.githubusercontent.com/89778503/224006179-d8137efb-5509-479a-bdc9-2ed8c8bfd19b.png)

I started with experimenting with individual items, as this was my first time trying to make realistic objects. 

---

## Light switch
I really liked the idea of a light switch, so I started looking up pictures of those and came across one that I thought looked good and would be doable, [see here](https://www.thespruce.com/thmb/QVcQTMJhLb8UIkdT3R8K2gLerBw=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/how-to-wire-and-install-single-pole-switches-1152330-hero-c1f0d5c3e39649f58e83f74a85e959eb.jpg).

I came across a CodePen and started playing with dimensions, shapes and colours. I quickly realised that changing someones work was 1. not really the point of the project and 2. pretty difficult if you wanted the change the colours. [This](https://codepen.io/ninadepina/pen/zYJBExx) was an attempt of mine.

---

## Rotating button
I found I was struggling with the 3D aspect, so I tried making something with functionality but in 2D. I thought a rotating button that could be used to activate something would be a good idea.

I made a square shape with a circle inside it, in 1 background property (didn't know that the background property has endless possibilities):
```css
background: radial-gradient(
    circle at center,
    #222630 0%,
    #222630 40%,
    #475265 40%,
    #475265 100%
);
```

Even with this 2D object I wanted it to act as real as possible. I did this by 'turning' the knob a little to far when turning it on. This creates an effect as if the knob falls in place:
```css
@keyframes bouncyTurnOn {
	0% { transform: rotate(0deg); }
	94% { transform: rotate(93deg); }
	100% { transform: rotate(90deg); }
}
```

---

## Review
Points of attention:
- Creating a clear concept
- Look into `color-mix`