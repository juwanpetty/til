# Simplified positions with CSS inset

WHen using absolute or fixed positioning, you can use the `inset` property to set all four sides (top, right, bottom, left) in a single declaration.

```css
.element-without-inset {
    position: absolute;
    top: 10px;
    right: 20px;
    bottom: 30px;
    left: 40px;
}


.element-with-inset {
    position: absolute;
    inset: 10px 20px 30px 40px; /* top right bottom left */
}
```

## Shorthand syntax

The `inset` property can also take one, two, or three values, similar to the `margin` and `padding` properties:

```css
/* One value: applies to all sides */
.element {
    position: absolute;
    inset: 10px; /* top right bottom left */
}
```

## Vertically and horizontally centering an element

If you have a height and width set on an absolutely positioned element, you can use `inset: 0` and `margin: auto` to center it both vertically and horizontally within its parent container.

```css
.parent {
    relative: position;
    width: 300px; /* specify width */
    height: 300px; /* specify height */
}


.child {
    position: absolute;
    inset: 0; /* top right bottom left */
    margin: auto; /* centers the element */
    width: 100px; /* specify width */
    height: 100px; /* specify height */
}
