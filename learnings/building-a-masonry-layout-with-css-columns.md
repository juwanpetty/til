# Building a masonry layout with CSS columns

To achieve this layout add a bunch of images inside a container and specify their width attribute

```html
<div class="masonry">
    <img src="image1.jpg" width="300" alt="Image 1" />
    <img src="image2.jpg" width="300" alt="Image 2" />
    <img src="image3.jpg" width="300" alt="Image 3"
    <!-- Add more images as needed -->
</div>
```

Then use the following CSS to create the masonry effect

```css
.masonry {
    column-count: 3 300px; /* Number of columns | Minimum size they should assume */
    column-gap: 1em; /* Gap between columns */
}

img {
  width: 100%;
  display: block; /* imgaes are inline elements by default */
  margin-bottom: 1em; /* Space between images, aligns with column-gap */
}
```
