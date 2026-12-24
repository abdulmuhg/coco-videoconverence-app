# CocoCon

An Android video conferencing app made for a Telkom University cloud computing integration assignment. It wires an Android client to QuickBlox, a hosted chat and video backend, for one-to-one and group video calls with screen sharing.

![Java](https://img.shields.io/badge/Java-Android-ED8B00?logo=openjdk&logoColor=white)
![QuickBlox](https://img.shields.io/badge/backend-QuickBlox%20WebRTC-3B5998)
![Status](https://img.shields.io/badge/status-not%20maintained-lightgrey)

## Features

- Sign in to a QuickBlox account and pick who to call from a user list
- One-to-one and group video or audio calls over WebRTC
- Incoming call screen, mute and camera toggles
- Screen sharing during a call
- Call settings such as resolution and bitrate

## How it's built

The app starts from QuickBlox's open-source Android video chat sample (`com.quickblox.sample.videochat.java`), rebranded as CocoCon and pointed at the assignment's own QuickBlox application. The images in `screenshots/` came with that sample.

| Package | Role |
| --- | --- |
| `activities/` | Login, user list (opponents), call and settings screens |
| `fragments/` | Video, audio, incoming call and screen share views |
| `services/` | Background login and call services |
| `db/` | Local cache of QuickBlox users |

Java · QuickBlox Android SDK (video chat over WebRTC, messages) · Firebase

## Running it

Create a QuickBlox application, put its application ID, auth key, auth secret and account key in `App.java`, and run on API 16 or newer.

## Status

A 2020 university assignment, kept as a record. Not maintained.
