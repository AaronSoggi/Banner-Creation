# Hero banner

A responsive hero banner component built with plain HTML and CSS.

## How to run it

Open `index.html` in a browser.


- `index.html` is the banner as designed.
- `variants.html` shows the same banner with the kind of content a CMS editor might enter.


## Decisions

**The banner grows with its content.** It uses `min-height` rather than a fixed height, so long titles or descriptions makes the banner taller instead of being cut off.

**Missing fields don't leave gaps.** Spacing is only added to an element when something comes before it (e.g. `.hero__title + .hero__description`), so if the CMS leaves out the label, description or button, everything still lines up.

**Readable on light and dark photos.** The darkening gradient uses the values from the spec. Because the gradient is based on the banner's height, long text on a light photo could reach a less darkened area. A second shade behind the text grows with the content to help maintain readability.

## Testing

`variants.html` covers:

- One-word title
- Three-line title with a five-line description
- Long button label
- No description
- No button
- Title only
- A very long single word
- A very light image

Manually tested on mobile, tablet and desktop widths for overflow and clipping.

## What I'd change with an extra 2 hours

- **Responsive images.** Serve smaller image sizes to phones with `srcset`, so they don't download a large desktop image.
- **Container queries.** The breakpoints are based on the screen width. Container queries would let the banner adapt to its own width, so it would also work in a sidebar or a two-column layout.
- **Focal point from the CMS.** Let editors choose which part of the image stays in view when it's cropped on narrow screens.
- **Automated checks.** At the moment I've tested by eye. I'd add automated tests that take screenshots at each breakpoint and flag any layout changes, plus an automatic accessibility scan.

## Image credits

- `mountains.jpg`: Photo by Benjamin Voros on [Unsplash](https://unsplash.com/photos/snow-mountain-under-stars-phIFdC6lA4E)
- `light.jpg`: Photo by film002 on [Unsplash](https://unsplash.com/photos/layered-mountains-fade-into-a-hazy-sky-XitGksuI2AY)
