# Similarity

Module: `front/app/webpack/src/regions/similarity`

URL: ``

Django Database table: `RegionPair`

## Overview

The similarity view is part of the [Regions webpage](Frontend-Regions-0-Main.md) is more complex and thus stored in its own module, `similarity`. `Similarity.svelte` is the entry point for this module. The module provides:

- a view of all Regions in the of the witness mapped to similarity matches and propagated matches
- a toolbar to parametrize which similarities are displayed
- a modal to display similarities

## Concepts: Similarities and the diffent types of similarities

### Similarities in general

Similarities are a match between 2 images (named $img_a$ and $img_b$ for convenience). In the database, this relationship is undirected: ${img_a} \leftrightarrow {img_b}$ is equivalent to ${img_b} \leftrightarrow {img_a}$. In the frontend, a similarity is a relationship between a `query image` and a `similarity image`. The `query image`'s name is used to run a database query which returns one or more similarities.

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

Manual similarities have been manually added by the user. 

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

## Functionalities

TODO image with a screenshot of a Region Row, squares for the different big parts, pills for small functionnalities

## Data lifecycle of similarities and propagations

Though similarities and propagations are conceptually different, in Svelte components they are treated as similarly as possible: they use the same data structure and components when possible.

In the Django database, "normal" similarities are represented as rows of the `RegionPair` table. They are the result of a similarity computation that has been launched by the user. Propagated similarities, on the other hand, may not exist in the database. They are computed everytime they need to be displayed by running recursive SQL queries between rows of `RegionPair`. These queries create relations between images that may or may not exist in the database. When the user annotates a propagated similarity,
- if the propagated similarity does not exist, it is stored as a new row in the `RegionPair`.
- else, the matching row is updated by setting  `RegionType.similarity_type=3`: it is now not just a computed similarity, but a propagation.

## Component hierarchy

![similarity component architecture](./img/Similarity.png)

## Toolbar: filtering through the displayed similarities


