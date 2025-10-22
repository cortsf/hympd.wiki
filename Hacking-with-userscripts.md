Use `socket.send()` with any the following arguments to control mpd:

- `toggle`
- `stop`
- `next`
- `previous` 
- `status` 
- `clear`
- `random`
- `repeat`
- `single`
- `consume`
- `updateAll`
- `volume,<int>`
- `playid,<int>`
- `deleteId,<int>`
- `playPath,<string>`
- `addPath,<string> `
- `seekCur,<int>`
- `update,<string>`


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


