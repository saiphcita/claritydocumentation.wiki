# Data module

This module conducts two main tasks: (1) encoding and uploading data to the backend; (2) identifying how much time each event on your site actually takes (notice that an event is something that the user does when visiting your site, e.g., "scrolling the screen," "clicking an image" etc. 

In order to complete these two main tasks, the module defines and uses the following sub-modules:

## Sub-modules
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
* Hash: it hashes a string.  However, it only does this if the input is longer than 9 characters. Hash also prevents collisions and integer overflow.
* Metadata: it generates and reads a cookie with the name '_clarity', separated by "|". Such cookie tracks and sends two elements: page and envelope. Envelope includes: envelope sequence, clarity current version, pageId, userId, sessionId, projectId, data to upload the cookie, and a Boolean Flag to indicate the end whether it is the last envelope. Page is conformed by: navigator and user agent or an empty string, current url based, referrer and a boolean flag to indicate if it is the last page to be sent.
* Metric: this documents defines several metric functions to be measure and track several data aspects such as count, accumulate, max, compute, track and reset. Count increases a number by one. Accumulate collects the time elapsed. Max returns the maximum value. Compute encodes both metric and value. Track appends the last measurement taken. Reset readjusts a given metric to an empty array.
* Ping: it sets a time interval based on the gap between two points in time: now and last. Ping also defines an 'end' function, which resets the time interval.
* Tag: it defines the 'tag' function, which establishes a tag structure as a key-value pair stored in a dictionary named 'data'. The data variable is encoded together with its event.  
* Target: it defines a track, reset, updates and compute functions which are used to track nodes within the DOM. 'Track' returns a node data, such as id and attributes together with the node itself. 'Observe' returns a node id, which is build with the id itself, a hashed selector, type, and layout as element. 'Update' actualizes a list named 'TargetData' which stores the id of the elements which were selected as Target. 'Compute' encodes an event together with its target. 'Reset' empties a dictionary named 'queue', which stores a key associated to a number and its Target Data.
* Token: it takes the metadata array and appends it to the array of tokens that are sent over if no other value with such metadata is already present. If there is any, an index is used instead. This avoids repeating the same value twice and saves bytes to be sent. 
* Upgrade: it improves the session from lean mode into the full mode retroactively from the start of the page in case a full fidelity playback is needed. Such change implies sending all backed up layout events to the server, since  the lean mode does not send any layout information - including discovery of DOM and mutations.  
* Upload: it defines several functions to be used when uploading data to the sever, such as start, queue, end, upload, stringify, send, and check. 'Start' initiates the following variables: active(bool), backupBytes(int), backup(empty array), events(empty array), transit(dict) and track(null).
'Queue' lines up information to be sent. When transmit is set as True (default), an upload is scheduled. Transmit is set to False when some events are triggered as part of an existing upload - like metric calculation -. Since trigger another upload is not desirable, the existing outgoing upload is enriched instead.
'End' clears a timeout variable, calls the upload function with a True argument, sets track to null and active as False.
'upload' computes (encodes) memory, target, metric, payload and data variables, concatenates them, counts the total bytes to be sent, sends them and clears out the events that have been dispatched 
'stringify' encodes payload's event and data as a string.
'send' uploads data as a POST request if a valid URL is defined in the settings
'check' inspects whether all the events were sent successfully. If not, reattempts to send them.