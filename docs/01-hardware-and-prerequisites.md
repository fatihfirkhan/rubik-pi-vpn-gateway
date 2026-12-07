# 01 - Hardware and Prerequisites

## Goal
List everything needed before starting, so each later step can be followed without surprises.

## Overview
The project runs on a **Thundercomm RUBIK Pi 3** and is managed entirely over SSH (headless). No monitor or keyboard is attached to the board. A separate computer handles flashing and remote administration.

## Hardware

| Item | Purpose |
|---|---|
| RUBIK Pi 3 development board | The VPN server |
| Power adapter, 12V / 3A (36W) | Powers the board |
| Ethernet (LAN) cable | Connects the board to the router |
| USB Type-C cable (data-capable) | Flashing the OS from the PC |
| Micro USB cable (data-capable), optional | Serial (UART) console |

## Computer
A separate Windows PC is used to flash the board and to connect to it afterwards.

| Software | Purpose |
|---|---|
| Qualcomm Launcher | Flashes the OS image onto the board |
| PowerShell with the built-in OpenSSH client | Remote access to the board |
| Web browser | Router admin page, FreeDNS, GitHub |
