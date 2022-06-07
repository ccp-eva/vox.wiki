# Layer Naming

- Use `Presentation Attributes` when exporting SVG from Illustrator
- ever layer has a unique, descriptive, and short name
  - e.g., use frog-eyes and pig-eyes to distinguish the corresponding eyes
- Only use lowercase and hyphens
- Do not use these characters: Underscore (_), Space (␣)
- There is no need to reflect a parent-child relationship in the layer names, as we can travere to these elements using JavaScript’s .parent and .children functions.
- You only need to name objects that you want to use/transform/edit in your JavaScript code.

### If you want to use our getGazeCoords() function: 
- use circles, not ellipses! we need cx, cy and r.
- be careful that circles have IDs on their own and not just the group id.