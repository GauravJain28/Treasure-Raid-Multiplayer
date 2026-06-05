# Treasure Raid Multiplayer

A multiplayer treasure hunt game built with C++, SDL2, and ENet networking.

## Setup

Install dependencies (Ubuntu):
```bash
sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev
```

## Build & Run

```bash
# Build
cd server && make
cd client && make

# Run (server first, then client)
./server   # supports offline single/double player
./client   # connects to localhost server
```

## Features

- Offline single player and local multiplayer
- Online multiplayer (localhost tested)
- Randomly generated maze maps

> **Note:** Online play is tested on localhost only. There may be a lag between server and client screens over network.

## Screenshots

![Menu](ss/men.png) ![Mode](ss/mode.png) ![Single Player](ss/sp.png) ![Double Player](ss/dp.png) ![Game Over](ss/go.png)
