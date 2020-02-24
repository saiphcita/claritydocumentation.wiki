# Layout module

This module tracks a website body, DOM, layout as boxes and their attributes.

## Imported Modules
* Boxmodel
* Discover
* Doc
* Dom
* Mutation

## Description

* Box model: it registers the document elements as boxes with their X and Y offsets.
* Discover:
* Doc: it defines the website document and body, together with its attributes on the client's side (Height, width, scroll and offset).
* Dom: it gets the DOM structure (ids, attributes, elements' parents and children, positions, selectors, etc.) and its updates, if any. 
* Mutation:  Since using javascript API doesn't trigger DOM mutation, this submodule and overrides the insertRule API and listen for changes manually.
