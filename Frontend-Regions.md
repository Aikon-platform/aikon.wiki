# Developper guide: the `Regions` view

The `Regions` view (`<app_name>/aikon/witness/<witness_id>/regions`) is the main page to view the contents of a Witness and the result of vision tasks carried out on it.

It is comprised of:
- a Django module (`front/app/regions`) providing an API
- a Django HTML template (`front/app/webapp/templates/webapp/regions.html`) providing an entry point for the webpage
- two Svelte modules (`front/app/webpack/src/regions` and `front/app/webpack/src/vectorization`) providing a graphical user interface for the `Regions` view. It is mounted by the Django template and communicates with the Django API.

---

## Webpage design (visual) and functionnalities overview

The webpage is divided in 2 parts, vertically: 
- On top is displayed the witness' title and several buttons. These allow run operations on the entire witness, or on all its regions: edit the witness's metadata, select, validate, delete or download regions, or switch to a different regions extraction.
- On the bottom are displayed the results of different computer vision tasks for the witness. The `Regions` view contains several sub-modules that can be displayed using tabs. These sub-modules will vary depending on the installed apps (configurated in `front/app/webpack/src/regions`).

---

## Svelte structure and sub-modules

`RegionList.svelte` is the entry point for the module. It contains tabs and handles the selection between sub-modules depending on the currently active tab.


Directory structure (only directories and entry points ar displayed)
```
├── modal
│   └── ModalController.svelte
├── similarity
│   └── SimilarityPage.svelte
├── vectorization
│    └── VectorizationPage.svelte
└── RegionList.svelte


```

### `Region.svelte`: the base unit to display a single region

`Region.svelte` is not a sub-module in itself, but a generic component used whenever possible to display a single region. Its behaviour can slightly change depending on the module or component in which it is included (for example, in the similarity view, it will display different metadata). It provides: 
- the image of the extracted region
- an overlay that displays metadata on the extracted region
- control buttons to copy the Region's ID or to open a modal

### regionStore

`regionStore.js` is the store used by the Regions module. It allows to store data outside of a component's context. This reduces the number of `fetch` queries needed to access data: when possible, queries are run when first mounting a component and results are saved in the store; when switching to another component and then switching back to this component, the stored data is served instead of having to re-fetch data. 

### All Regions

The default layout simply shows all regions that have been extracted from the witness in a grid display. It is included in `RegionList.svelte`. Each extracted region is displayed using the `Region.svelte` component. It uses the `regionStore` to store and retrieve query results.

### Per page

`PageRegions.svelte` displays all pages in a witness mapped to the regions extracted in those pages. It uses the `regionStore` to store and retrieve query results.

### Similarity

#### Overview

The similarity view is more complex and thus stored in its own module, `similarity`. `Similarity.svelte` is the entry point for this module. The module provides:

- a view of all Regions in the of the witness mapped to:
    - similarity matches: the result of a similarity matching task between two or more images. These images must previously have been extracted using a regions extraction algorithm.
    - propagated matches. Propagated matches allow to find similarities between documents automatically, without comparing them using a similarity algorithm. This is done by recursively propagating exact matches to a query image. If a query image has an exact match to an image in another document, and this other image has exact matches to other images in other documents, then the query image is matched to all of these exact matches.
- a toolbar to parametrize which similarities are displayed

![similarity component architecture](./img/Similarity.png)

#### Similarities and propagated similarities

Though similarities and propagations are conceptually different, in Svelte components they are treated as similarly as possible: they use the same data structure and components when possible.

In the Django database, "normal" similarities are represented as rows of the `RegionPair` table. They are the result of a similarity computation that has been launched by the user. Propagated similarities, on the other hand, may not exist in the database. They are computed everytime they need to be displayed by running recursive SQL queries between rows of `RegionPair`. These queries create relations between images that may or may not exist in the database. When the user annotates a propagated similarity, 
- if the propagated similarity does not exist, it is stored as a new row in the `RegionPair`. 
- else, the matching row is updated by setting  `RegionType.similarity_type=3`: it is now not just a computed similarity, but a propagation.



##### Smilarity matches

``

##### Propagation

`Propagated matches allow to find similarities between documents automatically, without comparing them using a similarity algorithm. This is done by recursively propagating exact matches to a query image. If a query image has an exact match to an image in another document, and this other image has exact matches to other images in other documents, then the query image is matched to all of these exact matches.

$$
{img_a} \text{<exactMatch>} \begin{pmatrix}{img_b}\end{pmatrix}
$$

$$
{img_b} \text{<exactMatch>} \begin{pmatrix}{img_c}&{img_d}\end{pmatrix}
$$

$$
\Longrightarrow {img_a} \text{<propagatedMatch>} \begin{pmatrix}{img_c}&{img_d}\end{pmatrix}
$$


#### Toolbar: filtering through the displayed similarities



### Vectorization

`Vectorization.svelte`

### Modal

---

## URL structure

---

## IDK
