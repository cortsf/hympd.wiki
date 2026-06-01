Use `socket.send()` with any the following arguments to control mpd. The user interface will/should update accordingly.

- `status` Call this to manually trigger an update of the interface. It doesn't mirrors MPD's `status` which is just for retrieving information. See [#11](https://github.com/cortsf/hympd/issues/11).
- `toggle` (play/pause)
- `stop`
- `next`
- `previous` 
- `clear`
- `random`
- `repeat`
- `single`
- `consume`
- `updateAll`
- `volume,<int>`
- `playId,<int>`
- `deleteId,<int>`
- `playPath,<string>`
- `addPath,<string> `
- `seekCur,<int>`
- `update,<string>`


See [MPD command referece](https://mpd.readthedocs.io/en/latest/protocol.html#command-reference) for more information

### Example
``` javascript
// ==UserScript==
// @run-at document-idle
// @match http://localhost:3003/*
// ==/UserScript==


if(window.location.pathname == "/queue"){
    document.querySelector('#currentSong').addEventListener('click', () => { socket.send('toggle') });
}
```


