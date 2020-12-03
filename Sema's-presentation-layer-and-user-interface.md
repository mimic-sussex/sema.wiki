Sema's presentation layer and user interface components provide the user with client-side navigation between dashboards with customizable layouts and a library of dynamic components (i.e., widgets such as code editors, visualizer, debugging tools). 

The main panels—Playground and Tutorial—are implemented with Svelte component hierarchies and controlled by a client-side routing system as application routes. The client-side routing system (Sema uses [Routify](https://routify.dev/)) allows the user to navigate between Tutorial and Playground without server redirects, all with client-side, single page application behaviour. Routes are generated automatically based on the ***routes*** folder structure   ([https://github.com/mimic-sussex/sema/tree/master/client/routes](https://github.com/mimic-sussex/sema/tree/master/client/routes)).

In the Playground panel, the user can customize his workspace and freely explore the live coding, language design, and ML workflows. 

![playground](https://github.com/mimic-sussex/sema/blob/master/docs/img/playground.png)


In the Tutorials panel, the user may engage in a guided tour with tutorials, each structured with a custom layout, different levels of granularity and gradually increased challenge.

![tutorial](https://github.com/mimic-sussex/sema/blob/master/docs/img/tutorial.png)



