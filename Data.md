# Data module

This module measures 

## Imported sub-modules
* Encode
* Hash
* Metadata
* Metric
* Ping
* Tag
* Target
* Token
* Upgrade
* Upload

## Description

* Encode: it encodes and queues ping, page, tag, target, upgrade, upload and metric events using Tokens. Tokens are generated differently based on each event information.
* Hash: it hashes a string ... if the input is longer than 9 characters. Hash also prevents collisions and integer overflow.
* Metadata: it generates and reads a cookie with the name '_clarity', separated by "|". Such cookie tracks and sends two elements: page and envelope. Envelope includes: envelope sequence, clarity current version, `pageId`, `userId`, `sessionId`, `projectId`, data to upload the cookie, and a Boolean Flag to indicate the end whether it is the last envelope. Page is conformed by: navigator and user agent or an empty string, current url based, referrer and a boolean flag to indicate if it is the last page to be sent.
* Metric: this documents defines several metric functions to be measure and track several data aspects such as count, accumulate, max, compute, track and reset. Count increases a number by one. Accumulate collects the time elapsed. Max returns the maximum value. Compute encodes both metric and value. Track appends the last measurement taken. Reset readjusts a given metric to an empty array.
* Ping: it sets a time interval based on the gap between two points in time: now and last. Ping also defines an 'end' function, which resets the time interval.
* Tag: it defines the 'tag' function, which establishes a tag structure as a key-value pair stored in a dictionary named 'data'. The data variable is encoded together with its event.  
* Target:
* Token:
* Upgrade:
* Upload:

