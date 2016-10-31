## Course Outline

### General Best Practices

- Sketch things in CodePen
- Inspect & play with Chrome Debugger
    - (Every browser has a debugger)
- Design for all browsers & devices
    - Responsive design
        - Plan for common device sizes
    - Cross-browser support
        - CanIUse.com
- Test Often
    - Install Chrome, Firefox, Safari
    - iOS & Android simulators
    - crossbrowsertesting.com, browserstack.com, etc

### HTML Best Practices

- Use markup based on meaning
    - What does this information mean?
        - Pick the tag(s) that match most closely
    - Use semantic tags when possible
- Don't use the style="..." HTML attribute.
- Assume content will change! Test with different lengths.
- Use a boilerplate, but understand how it works.

### CSS Best Practices

- Don't use the `<style>` tag.
    - DO Keep CSS in an external file (using `<link>`)
- Use a unique `<body class="...">`
- Responsiveness
    - Media queries
    - Percentage widths (where applicable)
    - Small # of breakpoints
- `!important` is evil!
- Use properties that all browsers support
    - Check [caniuse.com](http://caniuse.com)
    - proprietary styles
- Use classes often, IDs rarely, tags where applicable
    - Classes for reuse
    - Tags for things that should be sitewide
    - DRY principle: Don't Repeat Yourself
- Using Multiple classes to isolate behavior
- Concepts
    - Positioning - fixed, absolute, relative, static
    - Floats
    - Display types
    - Animation
    - Flexbox

- Learning & Improving
    - Learn SASS and/or LESS
    - Pop the hood - Inspect & Dissect
    - Get better with google
    - Good places to look
        - StackOverflow
        - CSS-Tricks
        - Net-tuts
        - Codrops
        - CodePen.io
    - Drill & Practice
        - CodePen
        - Chrome Debugger
    - Learn frameworks - GRIDS
        - Bootstrap
        - Compass