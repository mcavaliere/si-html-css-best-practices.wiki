## Course Outline

### General Best Practices

* Sketch things in CodePen
    - Inspect & play with Chrome Debugger
        - (Every browser has a debugger)
    - Design for all browsers & devices
        - Responsive design
            - Plan for common device sizes
        - Cross-browser support
            - CanIUse.com
    - Test Often
        - crossbrowsertesting.com, browserstack.com, etc
        - iOS & Android simulators
- HTML
    - Use markup based on meaning
        - What does this information mean?

            - Pick the tag(s) that match most closely
        - Use semantic tags when possible
    - Don't use the style="..." HTML attribute.
    - Assume content will change! Test with different lengths
    - Use a boilerplate, but understand how it works
- CSS3
    - Don't use the <style> tag.
        - DO Keep CSS in an external file (using <link>)
    - Use a unique <body class="...">
    - Responsiveness
        - Media queries
        - Percentage widths
        - Small # of breakpoints
    - !important is evil!
    - Cross-browser
        - caniuse.com
        - proprietary styles
    - Style classes often, IDs rarely, tags where applicable
        - Reuse
        - DRY
    - Using Multiple classes to isolate behavior
    - Concepts
        - Positioning - fixed, absolute, relative, static
        - Floats
        - Display types
        - Animation
        - Flexbox

    - Next Steps
        - Learn SASS and/or LESS
- Learning & Improving Techniques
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