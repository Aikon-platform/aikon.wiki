# Svelte Utils

Some tips and tricks for Svelte

## Auto-sync a `store` with `localStorage`

It's easy and it allows to store data to persist when the page is refreshed.

***WARNNG*** this only works if the store stores JSON-ifiable data (strings, lists, numbers, objects, boolean, undefined. See on [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)). If you try to store other values (like proxies), there WILL BE DATA LOSS.

```js
import { writable } from 'svelte/store';

const localStorageKey = "myKey";  // the key to access localStorage data
const defaultData = {};           // if the value is not found in the localStorage. could be anything

// when imitializing the store, it will be popuplated with contents of localStorage (or defaultData if data is not found in localStorage)
const myStore = writable(JSON.parse(localStorage.getItem(localStorageKey)) || defaultData);

// when the value of myStore is updated, write the ne value to localStorage
myStore.subsribe((value) => localStorage.setItem(localStorageKey, JSON.stringify(value)))
```

---

## Track changes in an object: `createNewAndOld()`

[Watchers](https://vuejs.org/guide/essentials/watchers.html) are a very nice Vue feature that tracks hanges in an object and allows to run a function when a change occurs. This feature sadly misses from Svelte, so we proposed our own implenation in `{svelteRoot}/src/utils.js`. 

**`createNewAndOld`** is a [closure](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures) that allows to track changes in an object. It provides:
- `set()`: a setter to define a new object
- `setCompareFn()`: a setter to define a custom comparison function. 
    - it compares the new object with the previous one, and will return a boolean (`true` if the new and old objects are the same, `false` otherwise)
    - passing a custom function allows to do a more than just an equality check, depending on the datatype the change tracker will handle, i.e. performng a deep equlity check on arrays.
    - signature `(any, any) => boolean`. it will receive the newly set object and the previously set object and
- `get()`: a getter to fetch the most recent value
- `getNewAndOld()`: returns an array of `[newObject, oldObject]`
- `same()`: `(void) => boolean`. compares `newObject` and `oldObject` using the user-defined comparison function (or a default one if none was provided) and returns `true` if both objs are the same, `false` otherwise.

```js
import { createNewAndOld } from "./utils.js";  // assuming you're using the current script is in `src/`

// non-deep equality between 2 arrays `y` and `x`
const equalArray = (x, y) =>
    Array.isArray(x) && Array.isArray(y)
    && x.length===y.length
    && x.every((e, idx) => e === y[idx]||undefined);

changeTracker = createNewAndOld();

changeTracker.setCompareFn(equalArray);  // set the comparison function
changeTracker.set([1,2]);                // set the initial value
changeTracker.get();                     // => `[1,2]`
changeTracker.set([1,2,3]);              // set a new value
changeTracker.get();                     // => `[1,2,3]`
changeTracker.getNewAndOld();            // => `[ [1,2,3], [1,2] ]`
changeTracker.same();                    // => `false`
```

---

## Custom form inputs in `ui`

Module: `front/app/webpack/src/ui`

Components: `InputDropdown`, `InputToggle`, `InputSlider` (more could be added later on).

Several custom components have been implemented to be reused in Svelte forms. These components:

- provide wrappers for external libraires (i.e. `Choices.js` in `InputDropdown`)
- have been styled to fit the rest of the app's UI
- define specific data structures for props and emit newly set values using Svelte's `createEventDispatcher`
- provide a bunch of interal optimizations

View code comments inside the component's Svelte files to see the props, data structures, emits etc.

### `InputDropdown.svelte`

What does `InputDropdown` do ?
- wraps around `Choices.js` library and implements a lot of it functionalities
- extends `Choices.js` with a custom option to add `Select All` and `Remove All` options to the dropdown
- handles single and multi input dropdowns etc. 

How to use?

```html
<script>
    import InputDropdown from "./ui/InputDropDown.svelte
    
    // variable to be updated
    let overlayFlip;

    // available choices
    const flipChoices = [
        { value:"h", label: "Flip horizontally" },
        { value:"v", label: "Flip vertically" },
        { value:"hv", label: "Flip horizontally and vertically" }
    ]

    // react to form changes
    const updateOverlayFlip = (e) => {
        overlayFlip = e.detail[0]
    }
</script>

<form>
    <InputDropdown choicesItems={flipChoices}
                   start={[]}
                   lightDisplay={true}
                   placeholder="Select"
                   title="Flip"
                   on:updateValues={updateOverlayFlip}
    ></InputDropdown>
</form>
```

How it looks:

![Inputdropdown](./img/InputDropdown.png)

### `InputSlider.svelte`

What does it do?
- wraps `noUiSlider` library and provides a subset of its functionnalities
- provides single input sliders and double input (range) sliders
- wraps the slider around min/max values, allows to provide a title, displays the currently selected values in a tooltip that follows the slider input.

How to use?

```html
<script>
    import InputSlider from "./ui/InputSlider.svelte";

    // variable to be updaed
    let overlayOpacity = 0.5;
    const startOverlayOpacity = overlayOpacity;    

    // function to update overlayOpacity
    const updateOverlayOpacity = (e) => overlayOpacity = e.detail;
</script>

<form>
    <InputSlider minVal={0}
                 maxVal={1}
                 start={startOverlayOpacity}
                 emitOnUpdate={true}
                 title="Opacity"
                 on:updateSlider={updateOverlayOpacity}
    ></InputSlider>
</form>
```

How it looks:
![InputSlider](./img/InputSlider.png)

### `InputToggle.svelte`

`InputToggle` is simply a button emitting a boolean value that visually looks like a switch.

How to use ?

```html
<script>
    import InputToggle from "./ui/InputToggle.svelte";

    // variable to update
    let overlay = false;

    // function to update
    const updateToggleOverlay = () => overlay = !overlay;
</script>

<form>
    <InputToggle start={false}
                 buttonDisplay={true}
                 toggleLabel="Overlay view
                 on:updateChecked={updateToggleOverlay}
    ></InputToggle>

</form>
```

How it looks:

![InputToggle](./img/InputToggle.png)

---

## Reset custom form inputs in the `ui` module

Module: `front/app/webpack/src/ui`

Components: `InputDropdown`, `InputToggle`, `InputSlider` and others.

### TLDR

Resetting is done 
- in the ancestor component by creating a Svelte `context` named `"resetTrigger"` containing a svelte `writable`. When the value of this writable is updated, custom form elements are updated.
- the form components themselves use `getContext("resetTrigger")` to get the writable and subscribe to it. When the writable's value changes, they must reset their values.

```js
// ParentComponent.svelte
import { setContext } from 'svelte';
import { writable } from 'svelte/store';

// init resetTrigger, and store it as a context
const resetTrigger = writable(window.crypto.randomUUID());
setContext("resetTrigger", resetTrigger);


// create a function to update its value. the new UUID is meaningless, a value change is all that"s needed
const doReset = () => resetTriger.svelte(window.crypto.randomUUID());
```

```js
// custom input elements: InputSlider.svelte, InputDropdown.svelte...
import { setContext } from 'svelte';

// get the writable from the context and subscribe to it. when the value changes, run `restInput()`
const resetTriggerContext = getContext("resetTrigger") || undefined;
resetTriggerContext?.subscribe(resetInput);

// a custom function to reset the input
function resetInput() => {/*...*/}
```

### Explanations

Resetting form input components means, from an ancestor component, trigger an update of the form input components. There are several ways to trigger a function in a child component from an ancestor: 
- exporting a function from the child so that it can be called in the parent
- listening to prop changes in the child
- using stores etc ([see here](https://www.reddit.com/r/sveltejs/comments/np9qc0/send_event_from_a_parent_to_child/)).

Using the context API has some advantages:
- you can batch trigger functions in child components with a common ancestor: all child component auto-inherit from their ancestor's context. this fits our use case: in forms, we want a single `reset` button to reset all form inputs at once.
- contrary to resetting using stores, resetting is isolated: several components can set their own `resetTrigger` contexts, and they will affect their descendant components only. For example,`InputSlider` inheriting from other compomnents will not be affected.
- implementation is easier that having to use stores 
- the context is just a trigger and is implementation independant. this means that the same trigger can be used to reset different inputs. in fact, `InputSlider`, `InputDropdown` and `InputToggle` all use the same `resetTrigger`
- the only problem will be if 2 ancestor components of a single input both call `setContext("resetTrigger")`. in those cases, the 2 ancestors will trigger a resetting of the same input

---

## `withLoading()`

---

## `showMessage()`

