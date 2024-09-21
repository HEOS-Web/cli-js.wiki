# System

1. [Basic](https://github.com/HEOS-Web/cli-js/wiki/Commands#basic)
    1. [receiveEvents(receive)](https://github.com/HEOS-Web/cli-js/wiki/Commands#receiveeventsreceive)
    2. [checkAccount()](https://github.com/HEOS-Web/cli-js/wiki/Commands#checkaccount)
    3. [signIn(username,password)](https://github.com/HEOS-Web/cli-js/wiki/Commands#signinusername-password)
    4. [signOut()](https://github.com/HEOS-Web/cli-js/wiki/Commands#signout)
    5. [sendHeartBeat()](https://github.com/HEOS-Web/cli-js/wiki/Commands#sendheartbeat)
    6. [rebootSpeaker()](https://github.com/HEOS-Web/cli-js/wiki/Commands#rebootspeaker)

## Basic

### receiveEvents(receive)
(De-)activate sending of unsolicited events by the HEOS system

|Parameter|Type|Description|
|---|---|---|
|receive|boolean|If events should be sent by the HEOS system or not

_HEOS command:_ `system/register_for_change_events` 

### checkAccount()
Check for a logged in HEOS account

**Returns:** Username, if logged in, null otherwise

_HEOS command:_ `system/check_account`

### signIn(username, password)
Sign in with the given username and password combination

|Parameter|Type|Description|
|---|---|---|
|username|string|The username
|password|string|The password for the given username

_HEOS command:_ `system/sign_in`

### signOut()
Sign out from the current HEOS account

_HEOS command:_ `system/sign_out`

### sendHeartBeat()
Sends a heart beat to the HEOS system

_HEOS command:_ `system/heart_beat`

### rebootSpeaker()
Reboots the HEOS device currently connected to

_HEOS command:_ `system/reboot`

# Player

1. [Basic](https://github.com/HEOS-Web/cli-js/wiki/Commands#basic-1)
2. [Volume](https://github.com/HEOS-Web/cli-js/wiki/Commands#volume)
3. [Playback](https://github.com/HEOS-Web/cli-js/wiki/Commands#playback)
4. [Queues](https://github.com/HEOS-Web/cli-js/wiki/Commands#queues)
5. [Quickselects](https://github.com/HEOS-Web/cli-js/wiki/Commands#quickselects)

## Basic

### Check for Firmware Update

### Get Players

### Get Player Info

## Volume

### Get Player Volume

### Set Player Volume

### Player Volume Up

### Player Volume Down

### Get Player Mute

### Set Player Mute

### Toggle Player Mute

## Playback

### Get Now Playing Media

### Get Play State

### Set Play State

### Get Play Mode

### Set Play Mode

## Queues

### Get Queue

### Play Queue Item

### Remove From Queue

### Save Queue

### Clear Queue

### Move Queue Items

### Play Next

### Play Previous

## Quickselects

### Set Quickselect

### Play Quickselect

### Get Quickselects

# Group

## Basic

### Get Groups

### Get Group Info

### Set Group

### Ungroup

## Volume

### Get Group Volume

### Set Group Volume

### Group Volume Up

### Group Volume Down

### Get Group Mute

### Set Group Mute

### Toggle Group Mute

# Browse

## Music Sources

### Get Music Sources

### Get Source Info

### Retrieve Metadata

### Set Service Option

## Browsing

### Browse

### Get Search Criteria

### Search

## Playback

### Play Station

### Play Preset

### Play Input

### Play URL

### Add to Queue

## Playlists

### Rename Playlist

### Delete Playlist