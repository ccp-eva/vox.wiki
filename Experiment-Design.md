# Contents
- [Pixels & Aspect Ratio](#pixels--aspect-ratio)
- [Paragraph / Line Break Support](#paragraph---line-break-support)
- [Keyshape](#keyshape)
- [Inkscape](#inkscape)

# Pixels & Aspect Ratio

Regardless of the software you use to create your SVG experiment (Illustrator, Inkscape, etc.), the **pixel size** does not matter in your composition. The only thing you should care about is your desired aspect ratio. For example, you could set 1920×1080 to achieve a 16:9 ratio:

<p align="center">
  <img width="460" src="images/setup-aspect-ratio.png">
</p>

Common *landscape* choices are:
- 1920×1080 → 16:9
- 1920×1200 → 16:10
- 1600×1200 → 4:3
- 2560×1080 → 21:9 (≈ Cinemascope)

To compare other resolutions to their corresponding aspect ratio, see: https://en.wikipedia.org/wiki/Display_resolution
<p align="center">
  <a href="https://en.wikipedia.org/wiki/Display_resolution"><img width="460" src="https://upload.wikimedia.org/wikipedia/commons/0/0c/Vector_Video_Standards8.svg"></a>
</p>


Note that you can query the user’s aspect ratio using `clientX` and `clientY`, and programmatically request to change the user’s device orientation (see [Issue #5](../../issues/5)).

# Paragraph / Line Break Support

Text with line breaks may not be supported by all programs. Some of them solve line breaks using the `tspan` attribute (see: https://stackoverflow.com/questions/16701522/how-to-linebreak-an-svg-text-within-javascript).  
`tspan` support

* Illustrator ✓
* Inkscape ✓
* Keyshape ✗
  * You can select to convert text to outline when exporting to SVG. However, this will create quite large files (as every font character will be replaced by their outlines). Therefore, one could create paragraph text in other programs and import that SVG into Keyshape.



# Inkscape
## Recommendations
- Since Inkscape has no real concept of project files, it is best to open files within Inkscape using the UI (Open Recent) instead of dropping files. Using open recent will respect the canvas.
- It is best to use Inkscape project files to preserve the ids.

## About Responsiveness
- remove width and height attribute from the svg
  - only viewbox should stay there
- **NB: After Exporting remove the width and height attribute from the SVG’s source**
- Select Border on-top for convenience in File → Document Properties
- Use these import settings for svg:

<p align="center">
  <img width="460" src="images/inksape-import-svg.png">
</p>

* NB: When importing an SVG, nested layer names will include arbitrary hashes


* Inkscape has *layers* and *objects*. Layers is showing only the top most hierarchy of the layers. So just work in the objects panel where you are able to created nested layers/objects.

<p align="center">
  <img width="460" src="images/inkscape-layer.png">
</p>


# Illustrator

* The default settings for new documents are fine
  * PPI 72
  *  Aspect ratio whatever you like
  * Use no bleeding
  * Color Mode: RGB
* When composing objects on the canvas, it is better to drag the object into a new Tab, and drag it from there in the composition. Otherwise existing layer names are removed.




* Bounding Box needs to be set tight to actual objects (i.e., no white padding around objects)