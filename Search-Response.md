Response payloads are built when the [Local Search Engine](https://github.com/olin-feist/Deroute/wiki/Local-Search-Engine-Overview) returns relevant website urls to send back. They are propagated back across the swarm and retrieved by the original searcher. Once received, they are appended to an array that contains all results and is returned to the [Browser Extension](#Browser) after 1 second via a timeout promise.

The response payload is built as follows:
```
 0: payload type
 1-65: original peer's public key
 65+: url list in json format
```