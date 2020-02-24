Welcome to the clarity wiki!

Clarity is a client-side JavaScript library that helps you understand how users view and use your webpage across all modern devices and browsers. Understanding how users navigate, interact and browse your website can provide new insights about your users. Empathizing with your users and seeing where features fail or succeed can help improve your product/site, grow revenue and user retention.

Clarity provides you all these insights by:

* Observing content layout, viewport, and user's interactions with the page
* Inspecting network requests on the page
* Logging the information by sending JSON objects to a specified endpoint

Clarity is a project in active development. While it's not yet ready for production use, we continue making improvements and encourage the community to join us in the process!

# Getting started

The easiest way to get started is to follow the installation guide

[Importing Clarity library](https://github.com/saiphcita/claritydocumentation/wiki/Importing-Clarity-Library)

## Pre Requisits

* A Website
* Some development experience


# Main modules
Clarity main modules are :

* Layout
* Interaction
* Diagnostic
* Data
* Core

![clarity](https://user-images.githubusercontent.com/1920117/75125013-693ea980-5678-11ea-95af-d4043a117626.jpg)

## Modules common functions

Each module including Clarity has the following  methods
```
start()
end()
```
### start()
When Clarity start function is called, the [Core](Core) module checks if the current browser running is compatible with clarity,
if the compatibility test passes, the Clarity start function, calls the start function of each module: 


```
core.start();
data.start();
diagnostic.start();
layout.start();
interaction.start();
```
if the compatibility test fails, non of the modules are initialized.

### end()





### Clarity config

Clarity's start functions can receive an optional config parameter, which is used to configure Clarity's behavior.

The config object is defined by the following interface:
```
export interface Config {
    projectId?: string;
    longtask?: number;
    lookahead?: number;
    distance?: number;
    interval?: number;
    delay?: number;
    expire?: number;
    ping?: number;
    timeout?: number;
    shutdown?: number;
    cssRules?: boolean;
    lean?: boolean;
    tokens?: string[];
    url?: string;
    onstart?: (data: ClarityInfo) => void;
		upload?: (data: string, sequence?: number, last?: boolean) => void;
}

```
## Config attributes
* projectId: The project id used as an identifier, this is specific for clarity projects created with through the Microsoft Clarity Website, all uploaded json packages contain the projectId, for identification purposes for the backend.
* longtask: Number in milliseconds that sets the limit for clasifing a task as long.
* lookahead
* distance
* interval
* delay
* expire
* ping
* timeout
* shutdown
* cssRules
* lean
* tokens
* url

* projectId: The project id used as an identifier, this is specific for clarity projects created with through the Microsoft Clarity Website, all uploaded json packages contain the projectId, for identification purposes for the backend.

* longtask: number in milliseconds that sets the limit for clasifing a task as long.

## Config methods callbacks

# onstart
onstart callback is called once clarity and all clarity modules are initialized.

# upload
upload callback is called each time the upload module uploads clarity events to the server.

