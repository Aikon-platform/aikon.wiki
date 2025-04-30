# Region Modals

Module: `front/app/webpack/src/regions/similarity/modal`

Vocabulary:
- a `Region` is a single region extracted from a document
- `Regions` are region extraction task

---

## Overview

Region modals display a region in large dimensions. They are contextual and the views they provide depends on the type of Region they display (i.e., there are some modal views that are specific for similarity regions).

--- 

## Architecture

- `ModalController`: entry point for the modal module. 
    - UI: a button that controlls the opening of the modal
    - internally, this component is responsible for mounting and unmounting the modal.
- `ModalBase`: the modal itself
    - UI: on the top part, tabs control the toggling between modals. The rest of the modal is occupied by a view that is a component corresponding to the current tab.
    - internally this is the component responsible to handle switching between modal views.

Internally, the display of all images is done using the `Region.svelte` component whenever possible. This allows to display an image and its metadata when possible.

---

## Determining the type of regions

The complexity of this module is that `Region` is a component that is used in different parts of the app, and a Region can have different meaning depending on where it's used. For example: 
- in `PageRegions`, a Region displays region extracted from a document
- in `SimilarRegions`, a Region is a similarity image, to display a similarity to a query image.

In turn, ModalBase contains displays components depending on this context: for similarities, `ModalSimilarity` and `ModalQueryExpansion` will be used, for example. 

The props passed to `ModalController` are used to determine implicitly the context that we're in.
- `mainImgItem` is the Region that was clicked and that we want to see in the modal
- `compareImgItem` is another region. If it is used, we assune that we're in a similarity. `mainImgItem` and `compareImgItem` are the 2 images in a similarity match. `compareImgItem` is the query image, and `mainImgItem` is the similarity (see the doc on similarities for more info).

---

## Available views

- All regions:
    - `ModalRegion`
- Similarity:
    - `ModalSimilarity`
    - `ModalQueryExpansion`

### `ModalRegion`

The basic view for a region. Simply displays it in large dimensions, with metadata, using `Region.svelte`.

![ModalRegion](./img/ModalRegion.png)

### `ModalSimilarity`

View a similarity in large dimensions. This provides two views and the user can toggle between them.

#### `ModalSimilaritySideBySide`

View the query image (`compareImgItem`) and the similarity image (`mainImgItem`) side by side, using the `Regions` component.

#### `ModalSimilarityOverlay`

View the similarity overlayed over the query image. 
- a form is provided to transform the overlay image so that it can be repositionned with precision, doing X/Y translations, rotations, flips... 
- internally, this is relatively simple: 
    - the output of form elements (sliders and dropdowns) are converted into values to be used in CSS transforms. 
    - a `$:` reactive statement combines all of these values into a single CSS rule. Since it's reactive, it is updated each time a new value is set on a form element. 
    - original values are stored in `consts` and when the user clicks on a "Revert" button, the original positioning is re-used. 

```js
// `overlayRotation` can be updated
let overlayRotation = 0;
// this stores the original value
const startOverlayRotation = overlayRotation;

// function that listens to changes in the rotation slider to update `overlayRotation`
const updateOverlayRotation = (e) => overlayRotation = e.detail;

// when clicking on 'Reset', `overlayRotation` is redefined to `startOverlayRotation`
const resetOverlayParams = () => {
    overlayRotation = startOverlayRotation;
}
```

|`ModalSimilaritySideBySide`                                    |`ModalSimilarityOverlay`                                        |
|---------------------------------------------------------------|----------------------------------------------------------------|
| ![ModalSimilaritySideBySide](./img/ModalSimilaritySideBySide.png) | ![ModalSimilarityOverlay](./img/ModalSimilarityOverlay.png)] |

### `ModalQueryExpansion`

`mainImgItem` and `compareImgItem` are 2 images in a similarity match, `compareImgItem` is the query image and `mainImgItem` is a matched image. `ModalQueryExpansion` does query expansion by using `mainImgItem` as the query image.

This component simply wraps `SimilarityRow.svelte` which displays all matches for the new query image, `compareImgItem`.

![ModalQueryExpansion](./img/ModalQueryExpansion.png)

---

## `setContext("isInModal", true)`

The `modal` module reuses a lot of pre-existing components from the `regions` and `similarity` modules. In some cases, these components need to implement specific behaviours when in a modal.

For example: `Region` opens `ModalController` which will eventually give acces to other `Region` components, so `Region` will recursively contain itself. 
- by default then, we could have the hierarchy: `Region/ModalController//Region/ModalController`: a modal can contain another modal. 
- to avoid this weird behaviour, we use the `isInModal` [context](https://svelte.dev/docs/svelte/context) so that `Modal//Region` does not contain `ModalController`.

```js
// in `ModalController.svelte`
import { setContext } from 'svelte';
setContext("isInModal", true);
```

Contexts are based on component hierarchy: all components inheriting from `ModalController` can access the `isInModal` context to implement modal-specific behaviour.

```js
// in Region.svelte
import { getContext } from "svelte";
const isInModal = getContext("isInModal") || false;
```

---

## Expand with new views

The modals module was conceived so that it can be easily expanded with new views inheriting from `ModalBase.svelte`:
- create your `newModalComponent`. It will be a direct child of `ModalBase`
- if necessary, modify `ModalController to accept new props
- modify `ModalBase` to add use data for your new component

Most of the work is done in `ModalBase` so we'll focus on that. 

In `ModalBase`, views  are identified by a unique ID (`"similarity"`...). Those IDs are defined in `AllowedViewIds`:

```js
// here, 3 views are allowed
const allowedViewIds = [ "main", "similarity", "expansion" ]
```

3 objects inherit from `allowedViewIds` and map view IDs to:
- a stringified tab name in `viewTabs` 
- components in `viewComponents`
- props in `viewProps`.

To update, you just need to add cases to append data for your new view to `viewTabs`, `viewComponents`, `viewProps`. There is no need to change the Svelte HTML template !

All those objets are populated dynamically using `allowedViewIds.map()`, so you just need to add new cases to the map function. 

```js
// example: add a component for vectorization. code is simplified for clarity

// add `vectorization` to `allowedViewIds`
const allowedViewIds = ["main","similarity","expansion","vectorization"]

// we define viewComponents by default
const viewComponents = { main: ModalRegion };

// dynamically populate `viewComponents`
Promise.all([
    // the components are dynamically imported to allow conditional imports (not shown here)
    import("./ModalSimilarity.svelte").then(res => res.default),
    import("./ModalQueryExpansion.svelte").then(res => res.default),
    import("./ModalVectorization.svelte").then(res => res.default)
]).then(([modalSimilarityComponent, modalQueryExpansionComponent, modalVectorization]) => {
    
    // we map on `allowedViewIds` and populate `viewComponents` matching value of `allowedViewIds` to a compnent name
    allowedViewIds.map((viewId) =>
        viewComponents[viewId] =
            viewId==="vectorization"
            ? modalVectorization
            : viewId==="expansion"
            ? modalQueryExpansionComponent
            : viewId==="similarity"
            ? modalSimilarityComponent
            : ModalRegion
        );
    })
}

// then, you also need to populate `viewTabs` and `viewProps` in the same manner !
```
