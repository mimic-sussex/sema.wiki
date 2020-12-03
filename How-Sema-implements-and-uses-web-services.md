Sema has a couple of JSON web services implemented for content extensibility. 

### the **Languages** service

The first service to consider is the **Languages** service, which indicates which languages are published and available to populate Sema with their assets.  You can find it in Sema's solution in [sema/assets/languages/languages.json](https://github.com/mimic-sussex/sema/blob/master/assets/languages/languages.json) or published in `https://YOUR-SEMA-INSTANCE/languages/languages.json`.

```
[{
    "name": "default"
  },
  {
    "name": "rubberduckling"
  },
  {
    "name": "nibble"
  },

  ...
```

Each language exists as a set of assets in a folder titled with the name of the language (e.g. `rubberduckling`). If you check the folder for the *rubberduckling* language [assets/languages/rubberduckling](https://github.com/mimic-sussex/sema/blob/master/assets/languages/rubberduckling) which includes the language grammar file (i.e. `grammar.ne`) and the language default example (i.e. `code.sem`).  


### the **Tutorial** service

The **Tutorial** service provides all the structure and content necessary for adding to Sema interactive Tutorial area. You can find it in Sema's solution in [sema/assets/tutorial/tutorial.json](https://github.com/mimic-sussex/sema/blob/master/assets/tutorial/tutorial.json) or published in `https://YOUR-SEMA-INSTANCE/tutorial/tutorial.json`.

```
[{
  "title": "Basics",
  "sections": [{
    "slug": "introduction",
    "title": "Introduction",
    "chapter_dir": "01-basics",
    "section_dir": "01-introduction"
  }, {
    "slug": "interface",
    "title": "Interface",
    "chapter_dir": "01-basics",
    "section_dir": "02-interface"
  }, {
```

The Tutorial service structures a *table of contents* and the respective hierarchy of chapters, sections and content. At the bottom of the hierarchy, for instance, chapter *Basics*, section *Introduction*, [sema/assets/tutorial/01-basics/01-introduction](https://github.com/mimic-sussex/sema/tree/master/assets/tutorial/01-basics/01-introduction) you will find the content that populates that tutorial entry upon combobox selection: 
* `index.md` – a markdown file with text content and code snippets to copy and past, which load into the Tutorial's side bar 
* `layout.json` – a JSON file with the layout items and code that the Dashboard and svelte-grid components need to render widgets and code editor content.


   