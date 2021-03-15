> **Index**
> 
> - [Were you on my server?](#were-you-on-my-server)<br>
> - [How can I stop you joining my server?](#how-can-i-stop-you-joining-my-server)<br>
> - [What should I be doing?](#what-should-i-be-doing)<br>
> - [Other](#what-should-i-be-doing)


### Were you on my server?

If the IGN was `creeper_dot_sh` and the IP was from the Sydney OVH node, **yes**.<br>
If it was from another IP address, like the Academic Research Network, that was **likely** also me.<br>
If the IP is from somewhere else and you have an offline server, **highly unlikely**.<br>
If none of the above, also **highly unlikely**.<br>

The following should appear in chat if there were no connection issues:
```
creeper_dot_sh joined the game.
* creeper_dot_sh appeared from the depths of cyberspace
<creeper_dot_sh> Hi, This server was found online through an automated scan.
<creeper_dot_sh> If having your server exposed to the public is news to you
<creeper_dot_sh> you can close the minecraft port on your router, or use a whitelist.
<creeper_dot_sh> For more information, you can find this script on Github under ObscenityIB/creeper
creeper_dot_sh left the game.
```

***

### How can I stop you joining my server?

In the case your sever is MEANT to be publicly accessible, like someone used this script on a VPS host or IP space you purchased.<br>
You can do a few things.<br>
The simplest is to **block** the IGN or IP address, but in the case your server is private or home-hosted, that **does not** solve the issue and you server is still open for **anyone** to join.<br>

***

### What should I be doing?

In the most ideal situation, the script should just have this entry when it tries to connect to your server:
```
Joining 127.0.0.1...


Console Client for MC 1.4.6 to 1.16.5 - v1.16.5 - By ORelio & Contributors
[MCC] [Settings] Loading Settings from /path/to/creeper/console-client/creeper.sh.ini
Cached session is still valid for IGN.
Retrieving Server Info...
Server version : Spigot 1.16.4 (protocol v754)
[MCC] Version is supported.
Logging in...
[MCC] Checking Session...
[MCC] Login failed :
[MCC] You are not whitelisted on this server!
[ERROR] Failed to login to this server.
```

You can **enable the whitelist** feature on vanilla and most other variants in this way...
1. Connect to the server using any method available
2. Run the command `/whitelist add <YOUR_IGN_HERE>`
3. Make sure you are on the list with `/whitelist list`
4. After everyone who is allowed to play is on the list, run `/whitelist on`
5. You should also make sure `white-list=true` is present in your `server.properties` file.

***

# Other questions?
### You can ask any question in the [Discussions](https://github.com/ObscenityIB/creeper/discussions) tab at the top.