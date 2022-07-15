Rider can debug Unity players, such as standalone players on Mac and Windows desktops, or players deployed to mobile devices or consoles. Debugging is usually over the network, but Rider also supports debugging iOS devices via USB. As of Rider 2021.1, Android USB debugging is not yet supported.

Rider’s “Attach to Unity Process” action in the Debug menu or available from the Unity drop down in the toolbar will list all available players and editor processes. It will try to group by project, showing the current project first, with the Unity editor and any helper processes, plus any standalone or device players. Then it will list any USB devices and finally other projects. When showing iOS USB devices, note that Rider is showing the device, and does not know if a Unity project is currently running.

For more details, please see [this blog post](https://blog.jetbrains.com/dotnet/2020/08/11/debugging-unity-players-over-network-and-usb-with-rider-2020-2/).

<img width="762" alt="Screenshot 2020-07-03 at 9 33 37 pm" src="https://user-images.githubusercontent.com/222659/86502209-958dd380-bd98-11ea-99b3-b05af00105f4.png" style="max-width:100%;">

While you can start debugging the editor instance for the current project here, it is easier to use the “Attach to Unity Editor” or “Attach to Unity Editor and Play” run configurations and just hit the Debug button to automatically attach.

## Troubleshooting

### My device doesn’t show up in the list

There are certain criteria that must be met in order to successfully debug a player:

* The player must be built with the _Development Build_ and _Script Debugging_ check boxes selected. Rider will only list development builds, but will grey out a player that has script debugging disabled.
* IL2CPP based players require Unity 2018.2 or above in order to build a player that supports the Mono debugging protocol.
* Networked players need to be on the same subnet. E.g. if a desktop has an IP address of `192.168.1.200`, then the player must also have an IP address in the range `192.168.1.x`.
* Networked players might be blocked due to firewalls. Players will continually broadcast a UDP message during execution, so please make sure that UDP messages are not blocked by firewalls. UDP messages are only broadcast within the current subnet, so make sure that the player is on the same subnet as the desktop machine running Rider.
* iOS USB debugging should work out of the box on a Mac and Linux, but requires iTunes or the Apple Mobile Device Service on Windows. It also requires the iOS Build Support module to be installed as part of the main Unity install.
* iOS USB debugging on Apple Silicon requires Rider 2021.3 or newer. If Rider is run as a native Apple Silicon app, it requires Unity 2021.2 or newer. Rider running as a Rosetta 2 app can work with older versions of Unity.
* Nintendo Switch developer kits have two network interfaces - wired and wireless. The UDP message is broadcast over the WiFi connection, so please make sure to configure both networks before debugging.

### Debugging does not show all fields and properties

When debugging a player or device, most debugging features should be available, however, it is possible that not all fields, properties and methods are available, as different platforms have different build requirements. For example, IL2CPP builds will apply code trimming to remove unused code. This might result in the debugger being unable to evaluate certain types or type
members.

### Didn't find the associated module for the breakpoint

This can happen due to various reasons:
1. IL2CPP backend can only be debugged via Attach ([issuetracker.unity3d](https://issuetracker.unity3d.com/issues/script-breakpoints-in-rider-dont-trigger-on-il2cpp-builds-with-script-debugging-enabled)). You may want to use env.var. UNITY_GIVE_CHANCE_TO_ATTACH_DEBUGGER=1 to start debugging from the very first frame.
2. Debug app targeting Apple silicon with Intel UnityEditor ([issue](https://youtrack.jetbrains.com/issue/RIDER-79895/Cannot-debug-Standalone-Unity-Player-with-IL2CPP-backend-if-started-from-Rider))

## Manual configuration

If Rider is unable to find the player or device and show it in the dialog, it can still be possible to debug the player by entering details manually. The player is using the standard Mono debugging protocol, so requires a simple host address and port to enable debugging. This can be found in the player log, and can be retrieved using something like `logcat` or XCode.

Use the “Add player address manually” option in the dialog to specify the details.

You can also use the [Mono Remote Debug](https://www.jetbrains.com/help/rider/Run_Debug_Configuration_Mono_Remote.html) run configuration to set up a persistent run configuration for the player.

## Firewalls

Firewalls might block devices, and prevent them from appearing in Rider’s “Attach to Unity Process” dialog. The Mono debugging protocol is simple TCP traffic on a port that is decided by the player. As long as this port is open, debugging should be possible.

If the firewall is blocking UDP or IGMP (Internet Group Membership Protocol) messages, the player might not show up in the list. Please update your system firewall appropriately.

### macOS

The macOS firewall is actually two firewalls, only one of which has a user interface.

The firewall that can be configured in the Security & Privacy System Preferences pane is the [application firewall](https://support.apple.com/en-us/HT201642) and is a coarse grained firewall that can allow or block incoming connections per-application. It is off by default (a suggested reason is that a firewall is [only useful if there are services unnecessarily listening at open ports](https://www.howtogeek.com/205108/your-mac’s-firewall-is-off-by-default-do-you-need-to-enable-it/)) but can be easily enabled. It is unlikely to cause problems blocking the UDP multicast packets required to list Unity players, but if this firewall is enabled, make sure that Rider can accept incoming connections. (A technical overview is availble in [the “Firewall” section here](http://newosxbook.com/bonus/vol1ch16.html).)

The second firewall is the [PF packet filter](https://manjusri.ucsc.edu/2015/03/10/PF-on-Mac-OS-X/), which has much more flexibility. Unfortunately, the default configuration **can prevent Unity players showing up in Rider's dialog**.

PF is disabled by default, but can be enabled by system components. For example, the application firewall will enable PF when the "Block all incoming connections" or "Enable stealth mode" checkboxes are selected. It is also used by Internet Sharing, and this can cause PF to be enabled even if Internet Sharing is not active.

You can see if PF is enabled by calling `pfctl -s info` (this requires root permissions, so you will likely need to use `sudo pfctl -s info`).

PF's enabled status is independent of the application firewall's status. It is not disabled when the application firewall is turned off, and must be controlled separately.

The default configuration for PF is set up in `/etc/pf.conf`, which doesn't set up any rules, but defines some "anchors" which can be used by the system to dynamically add rules (such as the Internet Sharing rules). These anchors are defined in `/etc/pf.anchors/com.apple`. It is possible to view the current rules and statistics using `pfctl -s all`, although this will only show the rules for the current anchor, which acts like a container. You can use this [`pfdump.sh` script](https://gist.github.com/vitaly/cd0024d232a3a134b00e5496e4e779b8) to recursively call `pfctl` to show all defined rules.

Once enabled, if a packet does not match an existing rule, it is allowed, and passes through the firewall, unless the packet includes any IP options. From `man pf.conf`:

```
allow-opts
      By default, IPv4 packets with IP options or IPv6 packets with rout-
      ing extension headers are blocked.  When allow-opts is specified
      for a pass rule, packets that pass the filter based on that rule
      (last matching) do so even if they contain IP options or routing
      extension headers.  For packets that match state, the rule that
      initially created the state is used.  The implicit pass rule that
      is used when a packet does not match any rules does not allow IP
      options.
```

Unfortunately, IGMP (Internet Group Membership Protocol) packets use [the RA IP option](https://tools.ietf.org/html/rfc2113), which means these packets are dropped. When Rider (or any other software) wants to join a multicast group in order to receive UDP messages, it must send an IGMP "join" packet. If PF is enabled, this outgoing IGMP packet is dropped, and the multicast group isn't joined, which means UDP multicast messages are not received. For Rider, this means Unity players do not show up in the dialog.

This can be fixed with the following configuration. Be careful with modifying `/etc/pf.conf` - make a backup first. Also, this file is recreated on system updates, so this configuration will need to be reapplied periodically.

> Please be careful with firewall configuration advice from the internet. Do not disable a firewall without good reason. Please verify any rules you add to firewall configuration to make sure that they are not opening the firewall more than necessary. If in doubt, please ask for help - speak to your system adminstrator or reach out to support.

Modify `/etc/pf.conf` to add the following two lines at the end of the file (the `pf.conf` file will require root permissions to edit):

```
anchor 'unity.udp/*'
load anchor 'unity.udp' from '/etc/pf.anchors/unity.udp'
```

Then add a file `/etc/pf.anchors/unity.udp` with the following content:

```
#
# Unofficial configuration to enable Unity UDP multicast messages from players
#


# From `man pf.conf`:
#
#  allow-opts
#          By default, IPv4 packets with IP options or IPv6 packets with rout-
#          ing extension headers are blocked.  When allow-opts is specified
#          for a pass rule, packets that pass the filter based on that rule
#          (last matching) do so even if they contain IP options or routing
#          extension headers.  For packets that match state, the rule that
#          initially created the state is used.  The implicit pass rule that
#          is used when a packet does not match any rules does not allow IP
#          options.
#
# The last sentence means that when pf is enabled, the default rule will drop
# any packet that includes IP options. Multicast group membership is handled
# by sending IGMP report/leave packets, which use the RA IP option to inform
# a router that it needs to look at this packet.
# This rule will allow outgoing IGMP packets that have options and that have
# a destination of 225.0.0.222 - the multicast group used by Unity players.
# It is kept deliberately precise so that it does not affect other IGMP
# packets. It can be loosened to allow IGMP packets for other groups.
#
pass out proto igmp from any to 225.0.0.222 allow-opts label "Unity player UDP multicast"

```

This rule will allow outgoing IGMP packets so that any application can join the `225.0.0.222` UDP multicast group. This is the group that Unity players use.

Then restart PF:

```
pfctl -d
pfctl -e -f /etc/pf.conf
```

Close the "Attach to Unity Players" dialog and reopen, and external players should now be listed.


## Support

If this document doesn’t help, please contact JetBrains support - support@jetbrains.com.

