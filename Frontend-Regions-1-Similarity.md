# Similarity

Module: `front/app/webpack/src/regions/similarity`

URL: ``

Django Database table: `RegionPair`

---

## Overview

The similarity view is part of the [Regions webpage](Frontend-Regions-0-Main.md) is more complex and thus stored in its own module, `similarity`. `Similarity.svelte` is the entry point for this module. The module provides:

- a view of all Regions in the of the witness mapped to similarity matches and propagated matches
- a toolbar to parametrize which similarities are displayed
- a modal to display similarities

---

## Concepts: Similarities and the different types of similarities

### Similarities in general

Similarities are a match between 2 images (named $img_a$ and $img_b$ for convenience). In the database, this relationship is undirected: ${img_a} \leftrightarrow {img_b}$ is equivalent to ${img_b} \leftrightarrow {img_a}$. In the frontend, a similarity is a relationship between a `query image` and a `similarity image`. The `query image`'s ID is used to run a database query which returns one or more similarities.

Similarities can be annotated into categories: `Exact match`, `Partial match`, `Semantic match`, `No match`, `User match`. In database terms, 
- `Exact match`, `Partial match`, `Semantic match` and `No match` are stored by the database column `RegionPair.category`. It is an integer column:

    |Match name     | DB value |
    |---------------|----------|
    |Exact match    | 1        |
    |Partial match  | 2        | 
    |Semantic match | 3        |
    |No match       | 4        |

- `User match` is a match that a user found useful to make, but that is none of the other matches. It is stored by the `RegionPair.category_x` database column, which is an array of user IDs. If a uses annotates a region with a `user match`, their ID is added to the array.

3 types of similarities exist. Different types are defined with the database column `RegionPair.similarity_type`. As with categories, it is a column with an integer type, each number pointing to a different similarity:
- *computed similarities* are the default ones. They are generated using a CV algorithm
- *manual similarities* are made by hand
- *propagated similarities* are generated using a propagation algorithm (which is not a computed vision task, but a recursive database query). See below for more info.

|Similarity type | DB value |
|----------------|----------|
|Computed        | 1        |
|Manual          | 2        | 
|Propagated      | 3        |

### Computed similarity

Computed similarities are the result of a similarity computation between two or more images, using for example a `SegSwap` algorithm. These images must previously have been extracted using a regions extraction algorithm.

### Manual similarities

Manual similarities ar manually added by the user. They do not have a similarity score. 

### Propagated similarity

Propagation allows to find similarities between documents automatically, without comparing them using a similarity algorithm. This is done by recursively propagating exact matches to a query image. If a query image has an exact match to an image in another document, and this other image has exact matches to other images in other documents, then the query image is matched to all of these exact matches.

Given $\leftrightarrow$ a normal similarity between two images and $\Leftrightarrow$ a propagated similarity, the logic behind propagated similarities is:

$$
{img_a} \leftrightarrow \begin{pmatrix}{img_b}\end{pmatrix}
$$

$$
{img_b} \leftrightarrow \begin{pmatrix}{img_c}&{img_d}\end{pmatrix}
$$

$$
{img_d} \leftrightarrow \begin{pmatrix}{img_e}&{img_f}\end{pmatrix}
$$

$$
\Rightarrow {img_a} \Leftrightarrow \begin{pmatrix}{img_c}&{img_d}&{img_e}&{img_f}\end{pmatrix}
$$

The propagated similarities may or may not exist in the database. In the algorithm, we create `RegionPair` objects without saving them to database, and without verifying if those objects exist. They are definitely saved when the user annotates the propagated match (defines what type of match it is, see `RegionPair.category`). If the object aldready exists in the DB, it is saved. Else, the object is updated, setting `RegionPair.similarity_type=3` to indicate it has been propagated.

---

## Functionalities

![Schema of the Similarity module](./img/SimilarityRowAnnotated.png)

- `1`: query image
- `2`: similarity matches saved to database
- `3`: propagated matches not yet annotated by the user
- `4`: add a manual match by the similarity image's ID
- `5`: single similarity image (`SimilarRegion.svelte`)
- `6`: annotate a match
- `7`: copy a similar image's ID (useful to add a manual match)
- `8`: button to open a modal (`ModalController.svelte`)

---

## Component hierarchy and data flow

![similarity component architecture](./img/SimilarityFlow.png)

Above: simplified schema of the module's architecture
- in blue are Svelte components, in yellow JS scripts, in green the Django app and database.
- straight lines between components represents hierarchy
- dotted lines indicate `fetch` queries to get data from the database
- lines to and from `similarityStore` indicate that data is fetched and retrieved from the store
- note: only the most important interactions with the store are indicated

### Architecture TLDR

Basically, 
- `Similarity` wraps `SimilarityToolbar` and `SimilarityPage`. 
- When parameters in `SimiarityToolbar` are set, the `similarityStore` is updated with the new user-defined filters. If necessary, backend queries are run to fetch similarities from the Django app. 
- `SimilarityRow` wraps `SimilarityMatches` and `PropagatedMatches`. Those components are passed query images. Theyt run database queries to find similarities. Since all similarities have the same structure (evn propagated), both components wrap the same `SimilarRegions`
- `SimilarRegions` is passed a promise that resolves to an array of similarity matches. It applies frontend filters to decide which matches should be displayed. 
- There is one `SimilarRegion` per similarity match. This component contains the buttons to annotate a match. Each time a match is annotated, a `fetch` query is run to the database to write or update data.
    - Propagations are saved to database when they are annotated. If the propagated match saved corresponds to a pre-existing row in the database, this row is updated.
- `Region` displays an image, metadata and buttons
    - One allow to copy the image's ID. 
    - The other is `ModalController` and allows to open a modal window to view the similarity

### `similarityStore.js`

The `similarityStore` is used by most components to fetch and share data. It is quite complex as it:
- stores filters defined in `SimilarityToolbar
- runs database queries to retrive similarity images, regions info etc
- holds a a lot of other functionnalities (pagination...)

Most stores, when possible and useful, are auto-syncd with `localStorage`. This ensures that data, and especially parameters defined in `SimilarityToolbar`, persist on page reload.

---

## Toolbar: filtering through the displayed similarities

![SimilarityToolbarAnnotated.png](./img/SimilarityToolbarAnnotated.png)

- `1`: simple similarity parameters
- `2`: additional similarity parameters
- `3`: propagated similarity parameters
- `4`: (backend param) select the regions extraction similarity images should come from
- `5`: (frontend param) score cutoff. Any match with a score under the one selected will be hidden
- `6`: (frontend param) hide matches based on their category/annotations. Hide exact matches, relative matches and so on.
- `7`: (backend param) set the recursion depth for the propagation algo. This will determine the maximum number of exact matches there can be in a propagation chain between a query image and propagated matches.
- `8`: (backend param) if set to `true`, propagated matches must come from the regions selected in `1`

Backend / frontend params:
- **backend params** will trigger a `fetch` to get new data, if needed. This query is done in `SimilarityMatches` and `PropagatedMatches`. There is scoping and change tracking to avoid running any unnecessary query.
- **frontend params** will simply trigger a frontend filtering. This is done in `SimilarRegions`
