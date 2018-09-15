[[The Game Object]] documentation (TODO later)

[[Planned Stuff]] for upcoming game features.


# Roadmap for September

_ | Date    | Goal 
--|---------|-------
☑️ | Mon 3   | Websockets 
☑️ | Thur 7  | Movement
☑️ | Sun 9   | Chat
_ | Wed 12  | Scrolling Map
_ | Sat 15  | Sprites
_ | Tues 18 | ...
_ | Sun 23  | ...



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

## Scrolling Map

- [ ] identify certain "critical" points that trigger "map slide" events when the main player reaches them.
- [ ] Render new MapBlocks from game data.
- [ ] Move the MapBlocks to their correct places.
- [ ] Update variables that are used to place players, objects, and chat boxes on the screen.  Make sure there are no bugs.
- [ ] **Final Test:** Able to traverse a large map from one side to the other without being bothered by rendering.

## Player Sprites and Animation

- [ ] use requestAnimationFrame() to make smooth movements between tiles.
- [x] add an image (or several images) that is drawn on the player canvas
- [ ] cat walking animation as player moves
- [ ] (**experiment**) try out CSS animations for changing the player image.

## temporary usernames

- [ ] use LocalStorage web APIs to temporarily save a unique username.
- [ ] server keeps usernames attached to client connections.
- [ ] server deletes the player object from the PlayerList when the client is disconnected.

## GamePlay

- [ ] Write down the following, and turn them into roadmarks.

NOTES:
- simple objective.
- requirements to complete objective.
- challenges along the way.
- things that will help you overcome those challenges.
- mechanics