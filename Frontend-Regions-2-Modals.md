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

### `ModalSimilarity`

### `ModalQueryExpansion`

---

## `setContext(isInModal, true)`
