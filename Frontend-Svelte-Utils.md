# Svelte Utils

Some tips and tricks for Svelte

## Auto-sync a `store` with `localStorage`

It's easy and it allows to store data to persist when the page is refreshed.

***WARNNG*** this only works if the store stores JSON-ifiable data (strings, lists, numbers, objects, boolean, undefined. See on [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify))

```js
import { writable } from 'svelte/store';

const localStorageKey = "myKey";  // the key to access localStorage data
const defaultData = {};           // if the value is not found in the localStorage. could be anything

// when imitializing the store, it will be popuplated with contents of localStorage (or defaultData if data is not found in localStorage)
const myStore = writable(JSON.parse(localStorage.getItem(localStorageKey)) || defaultData);

// when the value of myStore is updated, write the ne value to localStorage
myStore.subsribe((value) => localStorage.setItem(localStorageKey, JSON.stringify(value)))
```
