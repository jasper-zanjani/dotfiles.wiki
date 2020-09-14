:point_right: [Twitch IRC documentation](https://dev.twitch.tv/docs/irc/guide)

Connecting to Twitch requires the use of an OAuth token, which can only be granted by another web application. One such web application is made available [here](https://twitchapps.com/tmi/). The token obviates the need to specify a username, since the Twitch account's username is used.

- irc.chat.twitch.tv
- password must be oauth token (beginning with "oauth:")

### irssi
irssi allows you to connect directly from the command-line
```sh
irssi --connect=irc.chat.twitch.tv --password=$TOKEN
irssi -c irc.chat.twitch.tv -w $TOKEN
```

### weechat
:point_right: [Quickstart guide](https://weechat.org/files/doc/stable/weechat_quickstart.en.html#core_vs_plugins)

Commands:
- `/help`
- `/server add freenode chat.freenode.net`
- `/connect freenode`
- `/list`
- <kbd>Ctrl</kbd><kbd>x</kbd> switch between core and server buffers
- `/join #channel`

```
/server add twitch irc.chat.twitch.tv/6667
/connect twitch -password=oauth:......
```
The `/list` command is unavailable, but any Twitch streamer's chat can be joined by specifying the streamer's handle in **lowercase**.
```
/join #gmhikaru
```