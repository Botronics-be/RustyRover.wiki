The ratatui remote controller is basically a UI interface over a bluetooth client. It interprets the user commands from keyboard and transmits commands to the ble client, which is in communication with the ble server in the rusty rover.

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/remote_orga.png"/>

## The main.rs file

Contains all the ratatui UI features and the keyboard interaction. If you want tutorials on how to create your own TUI using ratatui, follow [these tutorials](https://ratatui.rs/installation/). In short, it is a loop checking keys events and then refreshing the state of the rendering.

## The tui.rs file

This file is used to as a state container for the terminal state, allowing us to restore the terminal state at the end of the remote usage.

## Ble client

Handles all commands comming from the TUI. It connects to the Rusty Rover by scanning all the available BLE servers available and matching the right name. (think to have only one instance of the server created at the same time or you wont be able to connect)