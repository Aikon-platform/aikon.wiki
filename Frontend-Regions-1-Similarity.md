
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

Propagated matches allow to find similarities between documents automatically, without comparing them using a similarity algorithm. This is done by recursively propagating exact matches to a query image. If a query image has an exact match to an image in another document, and this other image has exact matches to other images in other documents, then the query image is matched to all of these exact matches.

Given $\leftrightarrow$ a normal similarity between two images and $\Leftrightarrow$ a propagated similarity, the logic behind propagated similarities is:

$$
{img_a} \leftrightarrow \begin{pmatrix}{img_b}\end{pmatrix}
$$

$$
{img_b} \leftrightarrow \begin{pmatrix}{img_c}&{img_d}\end{pmatrix}
$$

$$
\Longrightarrow {img_a} \Leftrightarrow \begin{pmatrix}{img_c}&{img_d}\end{pmatrix}
$$


#### Toolbar: filtering through the displayed similarities
