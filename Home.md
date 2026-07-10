Welcome to the caighdean-bearla wiki!

# About the project

## Tech Stack History

### Generating Layout

When this was first started, I used React for layout, but quickly found that this was extremely cumbersome. There was just too much representational overhead for the amount of text being rendered. The learning curve may also be a deterrent for those coming in with no background in web programming. Furthermore, there was no need for the documents to have a high degree interactivity. Further it also forced me to pack translation keys into JSON files, which do not have any way to mark up the text.

At first, the best compromise I found for this purpose is using AsciiDoc (to HTML via [AsciiDoctor.js](https://docs.asciidoctor.org/)). This was found to have some major shortcomings (see Discussions tab).

After this an effort was made to find a replacement. This replacement needed to fit these requirements:
- Lookup/substitution of values by key
- Low layout boilerplate
- Macro support
- Output HTML
- Allow markup in translation keys.

At first, I found that the best fit for this task was Pug. For a while, this pages were generated with it. However, I eventually found that it had some drawbacks too:

- While the indentation-based blocks saved boilerplate code, it also led to readability issues. It was very easy to lose track of the nesting level, especially in larger documents.
- It was slow. After switching to bun and trying a TSX text-only (no React) approach, I found that the performance improved significantly.
- It was also easy to forget which language context you were in (in mixins, for example). Sometimes the JS syntax did not behave as expected.

The current build system uses Bun + kitajs/html + TSX, which sped the document generation time up by 35.5x (4400ms to 125ms).
