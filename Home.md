[[The Game Object]] documentation (TODO later)

[[Planned Stuff]] for upcoming game features.


# Current Roadmap

_ | Finish by | Goal 
---|-----------|-------
☑️ | Thursday, 7 Sept | Movement
☑️ | Sunday, 9 Sept | Chat
_ | Wednesday, 12 Sept | Animations



## ☑️ Websockets

- [x] connect to websocket. 
- [x] can send and receive JSON messages.
- [x] add (username) to list of players online.
- [x] remove (username) from the list.
- [x] view a list of all players online.
- [x] get status & attributes of players from server.

## ☑️ Players and Movement

- [x] other players are visible on the screen
- [x] player location is updated when receiving a relevant server message
- [x] setPos(x,y) directly moves player
- [x] define a fixed tick rate.
- [x] all active clients are sent a game tick message
- [x] player.setTarget(x,y) when you click or tap on a square.
- [x] movements visible by other clients.



## ☑️ Chat 

- [x] send/receive chat messages in a global chatroom.
- [x] draw chat messages above player's heads.
- [x] clear messages after some X amount of time.
- [x] add a chat bar & send button and the bottom of the screen.
- [x] **Final Test:** 2 people online can have a conversation.


## Player Sprites and Animation

- [ ] use requestAnimationFrame() to make smooth movements between tiles.
- [ ] add an image (or several images) that is drawn on the player canvas
- [ ] as player moves
- [ ] (**experiment**) try out CSS animations for changing the player image.
- [ ] (**experiment**) try out CSS animations for actually moving the canvas around the screen toward it's next tile.

## temporary usernames

- [ ] use LocalStorage web APIs to temporarily save a unique username.
- [ ] server keeps usernames attached to client connections.
- [ ] server deletes the player object from the PlayerList when the client is disconnected.

