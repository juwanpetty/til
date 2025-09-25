# Preventing layout shifts with images

Set a width and height on your images to prevent layout shifts. This helps the browser allocate the correct amount of space for the image before it loads, reducing unexpected shifts in content.

```html
<img src="image.jpg" width="600" height="400" alt="Description of image here" />
```

This is especially important for responsive designs where images may scale based on the viewport size. You can use CSS to ensure that images maintain their aspect ratio while being responsive:

```css
img {
  max-width: 100%;
  height: auto;
}
```
