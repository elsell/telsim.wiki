# Telsim WebSocket API

Telsim aims to emulate the behavior of the Tello quadcopter as faithfully as possible. This includes accepting the same command syntax as the Tello quadcopter. Supported commands are listed below. Support for advanced features will increase with time. 

Telsim accepts commands via a [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket), port 9990 by default. 

## Usage

To send a command to Telsim, open a WebSocket on Telsim's port (Default: 9990) and send a command. Supported commands are listed below.
_Example Code Will Be Placed Here_

## Supported Commands
|Command     |Description    |
|------------|---------------|
|reset       |Returns copter to the origin (0,0,0) facing north (0,0,-1) with a velocity of 0.|

