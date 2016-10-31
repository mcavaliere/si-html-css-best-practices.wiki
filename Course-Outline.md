## Course Outline

This is a rough list of things that are important for HTML and CSS best practices. We may not get to cover all of this in class, but review them and research them individually ongoing. They're all important, and will take practice to understand fully. 

**More resources for the class can be found in [the course CodePen](http://codepen.io/mcavaliere/pen/ZpdBLR).**

***

### General Best Practices
- Practice & play
- Ask a mentor
- Sketch things in [CodePen](http://codepen.io)
- Inspect & play with [Chrome Debugger](https://developer.chrome.com/devtools)
    - (Every browser has a debugger, too)
- Design for all browsers & devices
    - Mobile-first design
    - Responsive design
        - Plan for common device sizes
    - Cross-browser support
        - CanIUse.com
- Test Often
    - Install Chrome, Firefox, Safari
    - iOS & Android simulators
    - [crossbrowsertesting.com](crossbrowsertesting.com), [browserstack.com](browserstack.com), etc

### Essential CSS Concepts
- [Media Queries](https://code.tutsplus.com/tutorials/quick-tip-a-crash-course-in-css-media-queries--net-14531) (for Responsiveness)
- [Positioning](https://css-tricks.com/almanac/properties/p/position/)
- [Floats](https://css-tricks.com/all-about-floats/)
- [Display types](https://css-tricks.com/almanac/properties/d/display/)
- [Transitions](https://css-tricks.com/almanac/properties/t/transition/) (simple animation)
- [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Centering](https://css-tricks.com/centering-css-complete-guide/)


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
- Learn [SASS](http://sass-lang.com/) (or [LESS](http://lesscss.org/))


