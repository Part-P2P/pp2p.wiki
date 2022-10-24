Welcome to the **Part Peer to Peer** wiki!

# Installing PP2P
You can safely include the PP2P library via the HTML <script> tag:
```html
<script src='/main.js'></script>
```

# Dependencies
PP2P requires the [Peer.js](https://github.com/peerjs/peerjs) library to work.
```html
<script src="https://unpkg.com/peerjs@1.3.2/dist/peerjs.min.js"></script>
```

# Start `PP2P.js`
```js
const pp2p = PP2P;  // Start PP2P Object
pp2p.defineServer('https://example.com/');
```
## `defineServer(<SERVER URL>);`
With this function you define the server where the ping is performed to compare connections

# `PP2P.js` event
## `pp2pOn`
It triggers when the peer connection is completed
**`id.detail`** the peer connection ID<br>
```js
document.addEventListener('pp2pOn', function(id) {
  console.log(id.detail);
});
```
## `clientData`
It trigger when the peer connection receive data from `pp2p.send('client'`<br><br>
**`content.detail.requestId`** -> Request ID, received from `pp2p.send('client'`<br>
**`content.detail.content`** -> Content of the request
```js
document.addEventListener('clientData', function(content) {
  console.log(content.detaul);
});
```

## `serverData`
It trigger when the peer connection receive a response from request `pp2p.send('server'`<br><br>
**`content.detail.requestId`** -> Request ID, received from `pp2p.send('client'`<br>
**`content.detail.content`** -> Server response from the request
```js
document.addEventListener('serverData', function(content) {
  console.log(content.detail);
});
```

***

# Methods
Send a request
`pp2p.send(<METHOD>, <MESSAGE>)`
## `client`
Send a request without a response to other client<br>
```js
pp2p.send('client', 'ciao');
```
## `server`
Send a request with a response to the server<br>
**IF `message.url` IS EMPTY `PP2P` WILL USE `this.server` (`PP2P.server`)**<br>
### GET
Normal URL:
```js
pp2p.send('server', {type:'GET'});
```
<br>
Custom URL:
```js
pp2p.send('server', {type:'GET', url:'https://example.com/myNewUrl'});
```
### POST
Normal URL:
```js
pp2p.send('server', {type:'POST', headers:['Content-Type: application.json'], body:{ciao:1,ciei:2}});
```
<br>
Custom URL:
```js
pp2p.send('server', {type:'POST', 'url':'https://example.com/otherUrl', headers:['Content-Type: application.json'], body:{ciao:1,ciei:2}});
```
## `connect`
Connect to another peer:<br>
```js
pp2p.connect(<PEER ID);
```
***
# Public values
## `pp2p.connect`
**BOOLEAN** | True if connected
## `pp2p.dominant`
**BOOLEAN** | True if dominant
## `pp2p.server`
**STRING** | The "ping" server
## `pp2p.peer`
**METHOD** | The Peer.js main method
## `pp2p.connection`
**METHOD** | The Peer.js connection method
