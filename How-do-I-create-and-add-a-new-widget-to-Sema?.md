Sema's Playground and Tutorials provide a grid-based dashboard system with widgets, that you can extend with your own components. 

This page provides you with everything you need to understand and program your own component and be able to drag it to Sema's playground or tutorial. 

Once your component is concluded and tested, you might want to contribute it to the main repo with a pull request.

### What is a widget in Sema?

A widget is a high-level user interface component with a specific set of functionalities. In Sema there are a few kinds of default widgets:

* Editors – code editors to edit the domain-specific language, the machine learning models Javascript code and the BNF grammar code. 
* Visualizers – the Audio Analyser provides a spectrogram and waveform visualizer
* Debugger – tools that help you to inspect specific parts of the workflow, such as the grammar compiler output, the generated DSP code output, or even utility tools to which we can stream specific Sema data. 

You can create a widget just like these by adding a Svelte component to the codebase. What is a [Svelte](https://svelte.dev/tutorial/basics) component, you may ask? 

"A component is a reusable self-contained block of code that encapsulates HTML, CSS and JavaScript that belong together, written into a .svelte file"  – [Svelte](https://svelte.dev/tutorial/basics) tutorial.


For instance, below is the code for StoreInspector.svelte, the simplest Sema widget that shows values from Sema's stores, which we use to manage the Sema's application state. 

```
<script>
  import { items } from "../../stores/playground.js"
</script>

<style>
.container {
  position: relative;
  width: 100%;
  height: 100%;
  border: none;
}

.scrollable {
  flex: 1 1 auto;
  margin: 0 0 0.5em 0;
  overflow-y: auto;
}
</style>

<div class='container scrollable'>
  <pre> { JSON.stringify($items, null, 2) } </pre>
</div>
```

Additionally, your component will have to subscribe and/or publish specific messages to the environment through the Sema's messaging system. 
Finally, the data that your component creates and manipulates, needs to be managed and persisted across sessions. 

We will look into these aspects separately in the next sections.

### Where do I create a widget in Sema?

If you examine the structure of the repo and navigate to the folder `sema/client/components/widgets` you will find the StoreInspector widget alongside other widgets, such as the Analyser (a more complex widget for graphics rendering in an HTML canvas) or the LiveCodeParse output, which renders the AST or error from parsing. 

So this folder is where you can add you widget.

### What do I need to do to manage the data and application state for my widget?

If you read the wiki page about [Stores](https://github.com/mimic-sussex/sema/wiki/How-do-the-Svelte-stores-in-Sema-work%3F), you need to extend a few functions with the type of your widget (i.e. YOUR-WIDGET-TYPE):

in the *createNewItem* function, you need to add a case clause for your widget type 
```
/**
 * The @createNewItem function creates a new widget as new grid item object with properties that will be (de)serialized to the layout 
 * It wraps up components (e.g. editor) with a considerable load time and needs to be asynchronous
 * * NEED TO use traditional function declaration to prevent Temporal Dead Zone issue 
 */
export async function createNewItem (type, content){
	let component;
	switch (type) {
		case "storeInspector":
			component = {
				component: StoreInspector,
				background: "#d1d5ff",
			};
			break;

		case "YOUR-WIDGET-TYPE":
			component = {
				component: Analyser,
				background: "#ffffff",
				mode: "",
			};
			break;
                ...
```


hydrateJSONcomponent

sidebarDebuggerOptions
