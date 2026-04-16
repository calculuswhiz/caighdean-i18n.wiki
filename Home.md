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

I found that the best fit for this task was Pug.
