
"a store is simply an object with a subscribe method that allows interested parties to be notified whenever the store value changes." – 
[Svelte tutorial](https://svelte.dev/tutorial/writable-stores)

Svelte provides a pattern called *stores* for isolating values that need to be accessed by multiple components or modules. It is a way to organise your application state across.

There are groups of stores for Sema's main application areas Playground and Tutorial:
 


```
/**
 * @storable wraps the Svelte "writable store" pattern to automatically synchronize a store with local storage 
 * * synchronize here is bidirectional which means both serializing the store value to a corresponding local storage item
 * * and reading from a local storage item and hydrating the JSON descriptors
 * ! HANDLE WITH CARE, requires a good understanding of the Svelte store mechanism, the concepts of serialisation and hydration, and local storage
 * @key text descriptor for the store in the local storage
 * @initialValue initial default value for store
 */
export function storable(key, initialValue) {
	const store = writable(initialValue); // create an underlying store
	const { subscribe, set, update } = store;

	let json = localStorage.getItem(key); // get the last value from localStorage
	if (json) {
		// set( JSON.parse(json));
		set(JSON.parse(json).map(item => hydrateJSONcomponent(item))); // use the value from localStorage if it exists
	}

	// return an object with the same interface as Svelte's writable() store interface
	return {
		set(value) {
			localStorage.setItem(key, JSON.stringify(value));
			set(value); // capture set and write to localStorage
		},

		update(cb) {
			const value = cb(get(store)); // passes items to callback for invocation e.g items => items.concat(new)
			this.set(value); // capture updates and write to localStore
		},

		get() {
			return localStorage.getItem(key);
			// return get(store);
		},

		subscribe, // punt subscriptions to underlying store
	};
}
```