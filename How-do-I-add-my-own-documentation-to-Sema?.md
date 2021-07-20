Sema contains a documentation system that serves as a reference guide to the various aspects of the system. If you add something to sema, such as a widget, you may want to document it using the same system. If you choose to do so we have made it easy to add additional pages of documentation, please follow the steps below.


## Step 1
All pages of the documentation consume a markdown file, so to add your documentation you need to create a `yourfilename.md` file in the `assets/docs/` folder. You will see existing documentation such as `default-language.md` already exists here.

## Step 2
In order for the new documentation to be served up by the website, we need to add an entry to the file `/assets/docs/docs.json` which might look as follows:

```
[
  {"path":"./welcome", "name":"Welcome", "file":"welcome", "subs":[]},

  {"path":"./default-language", "name":"Default Language", "file":"default-livecoding-language", "subs":[]},

  {"path":"./intermediate-language", "name":"Intermediate Language", "file":"sema-intermediate-language", "subs":[]},

  {"path":"./javascript-editor-utils", "name":"JavaScript Editor", "file":"javascript-editor-utils", "subs":[]},

  {"path":"./machine-learning", "name":"Machine Learning", "file":"machine-learning", "subs":[]},

  {"path":"./load-sound-files", "name":"Load Sound Files", "file":"sample-loading", "subs":[]},
  
  {"path":"./maximilian-dsp-api", "name":"Maximilian API", "file":"maximilian-dsp-api", "subs":[]},
  
  {"path":"./your-documentation", "name":"Your Documentation Name", "file":"your-documentation-file", "subs":[]},

]
```

`path` is the URL slug that is used. For example, `"path":"./default-language"` displays in the URL bar as `http://localhost:5001/docs/default-language`. It is a good idea to pick a lower cased and hyphenated version of the title of the documentation page it directs to.

`name` dictates the name of the documentation page as it will be displayed in the navigation sidebar.

`file` is the name of the markdown file you have created. There is no need to include .md file extension.

`subs` is where the sub sections of your documentation will be stored. include this, but leave it empty as it will be generated dynamically from your markdown file.

Once you have followed steps 1 and 2 the markdown file you made will have been successfully added to your version of sema, take a look!

## Markdown formatting
Some important points to make best use of markdown formatting within the documentation system.

- `# H1 style` headers will be treated as sub sections, and appear as navigable links in the navigation sidebar.
- ` ``` code blocks ``` ` will be appear with a copy button on the top right hand corner.