# Interaction module

This module tracks how a user interacts with the website. To accomplish this goal, the module has the following sub-modules:

## Modules
* Pointer
* Resize
* Scroll
* Selection
* Unload
* Visibility

## Description

* Pointer: it tracks the mouse and touch events (up, down, move, click, mouse wheel, double click, touch start, touch move and touch cancel).
* Resize: it registers the window height and width when the browser is resized.
* Scroll: it sends the generated X and Y offsets when the screen is scrolled, either vertically or horizontally.
* Selection: it encodes the data produced by a selection event as a node (anchorNode).
* Unload: it indicates when an user leaves a page 
* Visibility: ir returns whether the document is visible or not. 