# Layout module

This module focuses on tracking the body of a website, its DOM, and the general layout of the website by mapping the design into boxes with attributes.

## Imported Modules
The Layout module uses the following modules:
* Boxmodel
* Discover
* Doc
* Dom
* Mutation

## Description

* Box model: it registers the document elements as boxes with their X and Y offsets.
* Discover: transverses the HTML document node by node, for each node that it is transversing it calls a function named "Process Node." The purpose of Process Node is to go through each node and add all related Clarity tracking functionality. 
* Doc: it defines the website document and body, together with its attributes on the client's side (Height, width, scroll and offset).
* Dom: it gets the DOM structure (ids, attributes, elements' parents and children, positions, selectors, etc.) and its updates, if any. 
* Mutation:  Since using javascript API doesn't trigger DOM mutation, this submodule and overrides the insertRule API and listen for changes manually.
