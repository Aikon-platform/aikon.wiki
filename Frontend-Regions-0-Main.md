# Developer guide: the `Regions` view

The `Regions` view (`{appName}/aikon/witness/{witnessId}/regions`) is the main page to view the contents of a Witness and the result of vision tasks carried out on it.

It comprises:
- a Django module (`front/app/regions`) providing an API
- a Django HTML template (`front/app/webapp/templates/webapp/regions.html`) providing an entry point for the webpage
- a Svelte module (`front/app/webpack/src/regions`) providing a graphical user interface for the `Regions` view. It is mounted by the Django template and communicates with the Django API.

---

## Webpage design (visual) and functionalities overview

The webpage is divided in 2 parts, vertically:
- On top is displayed the witness' title and several buttons. These allow run operations on the entire witness, or on all its regions: edit the witness's metadata, select, validate, delete or download regions, or switch to a different regions extraction.
- On the bottom are displayed the results of different computer vision tasks for the witness. The `Regions` view contains several sub-modules that can be displayed using tabs. These sub-modules will vary depending on the installed apps (configurated in `front/app/webpack/src/regions`).

---

## URL structure

```
{appName}/witness/{witnessId}/regions/?tab={tabId}&sp={spNo}&vp={vpNo}
```

Where:

- `tabId` (`all|page|similarity|vectorization`) is the ID of the tab we're on
- `spNo` (`Number`) is the current page number in the pagination of the `similarity` tab
- `vpNo` (`Number`) is the current page number in the pagination of the `vectorization` tab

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

![A Region](./img/Region.png)

### regionStore

`regionStore.js` is the store used by the Regions module. It allows to store data outside a component's context. This reduces the number of `fetch` queries needed to access data: when possible, queries are run when first mounting a component and results are saved in the store; when switching to another component and then switching back to this component, the stored data is served instead of having to re-fetch data.

### All Regions

The default layout simply shows all regions that have been extracted from the witness in a grid display. It is included in `RegionList.svelte`. Each extracted region is displayed using the `Region.svelte` component. It uses the `regionStore` to store and retrieve query results.

![All regions screenshot](./img/AllRegions.png)

### Per page

`PageRegions.svelte` displays all pages in a witness mapped to the regions extracted in those pages. It uses the `regionStore` to store and retrieve query results.

![Per page view screenshot](./img/PageRegions.png)

### Similarity

See the [Similarity documentation](https://github.com/Aikon-platform/aikon/wiki/Frontend-Regions-1-Similarity) ([Markdown file](./Frontend-Regions-1-Similarity.md))

### Vectorization

See the [Vectorization documentation](https://github.com/Aikon-platform/aikon/wiki/Frontend-Regions-3-Vectorization) ([Markdown file](./Frontend-Regions-3-Vectorization.md))

### Modal

See the [Modals documentation](https://github.com/Aikon-platform/aikon/wiki/Frontend-Regions-2-Modals) ([Markdown file](./Frontend-Regions-2-Modals.md))

