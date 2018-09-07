[[The Game Object]] documentation (TODO later)

[[Planned Stuff]] for upcoming game features.


# Current Roadmap

Finish by         | Goal Name
------------------|--------------------
friday, 7 Sept | Move and Chat



## Websockets :heavy_check_mark:

- [x] connect to websocket. 
- [x] can send and receive JSON messages.
- [x] add (username) to list of players online.
- [x] remove (username) from the list.
- [x] view a list of all players online.
- [x] get status & attributes of players from server.

## Players and Movement

- [x] other players are visible on the screen
- [x] player location is updated when receiving a relevant server message
- [x] setPos(x,y) directly moves player
- [x] define a fixed tick rate.
- [x] all active clients are sent a game tick message
- [ ] player.setTarget(x,y) when you click or tap on a square.
- [ ] **Final Test:** moveTo(x,y) reaches the correct destination at a uniform speed, regardless of rendering frame rates.
- [ ] (*deferred*) use requestAnimationFrame() to make smooth movements between tiles.



## Chat 

- [ ] send/receive chat messages in a global chatroom.
- [ ] draw chat messages above player's heads.
- [ ] clear messages after some X amount of time.
- [ ] add a chat bar & send button and the bottom of the screen.
- [ ] **Final Test:** 2 people online can have a conversation.




