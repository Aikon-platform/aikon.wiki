# AIKON Data Model
![AIKON model drawio](https://github.com/user-attachments/assets/605803c8-6050-41ea-a849-26d6c1bb3edd)

The data model of AIKON is developed to be a flexible tool for historical sources description. Centered around the notion of witness, an agnostic notion to describe a document, it is inspired by established standards for heritage data, such as [CIDOC CRM](https://cidoc-crm.org/).

## Main Entities
To describe a large variety of heritage documents and adapt to different media, the AIKON data model is developed around three key notions: Witness, Series and Work. These concepts aim to provide a baseline for describing historical sources and their intellectual content, with a focus on the material aspects of the objects.

### Witness
> Denotes the physical objects or primary sources preserved in institutions. Digitization is attached to the witness level, allowing for direct association between the physical object and its digital representation.

The **witness** is the starting point of the semi-automatic workflow. The platform is developed around this key concept, and all processes the user may want to apply start with the inputting of a witness and its digitization.

#### Digitization
One or multiple **digitization**(s) are attached to a witness. Users can import digitizations in **PDF**, **IIIF manifest** or **image files** format in the witness form.

#### Content
> Embodies the specific manifestation of a work within a witness.

Within a witness, **contents** allows for a representation of complex relationships between works and witnesses, including situations in which multiple works exist within a single physical object.

### Series
> Encompasses a group of witnesses sharing a common coherence, such as volumes of an edition or manuscript fragments held in different institutions.

**Series** are groups of witnesses that need to be studied as a specific object due to their material reality (contrary to document sets; which are created by users to match their individual research needs).

### Work
> Represents the abstract intellectual production, encompassing the core ideas and content across various manifestations.

## Computer Vision Workflow
### Regions
#### Region Pair
### Document Set
### Treatment
## External Referencing
### Place
## Django Implementation
### PostgreSQL and Migrations
### Model Classes
### Populating Views
### Adding New Tables
See the module (under construction) documentation for more details on how to create a new module.