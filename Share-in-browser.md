We'll have a wasm app where user selects the files to share and we'll implement BitTorrent over WebRTC to sync the file over multiple browsers P2P.  
Something similar to https://wormhole.app/

Flow:
- User1 starts the webapp
- Selects a local file
- We generate a link, and the user is sending it to User[2..n]
- UserN opens the link and the webapp starts
- This app discovers User1 (and others) for this file and starts the transfer
- UserN will act like a seed, too, sending content to others

We can use https://github.com/webtorrent/webtorrent

# Implementation

1. egui to build the GUI in wasm
2. from there call js to use we torrent
3. for starters we'll rely on the public tracker and DHT linked from magnet link but in future as we want to offer more privacy we'll implement our own