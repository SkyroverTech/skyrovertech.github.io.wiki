![](https://github.com/SkyroverTech/skyrovertech.github.io/blob/master/img/wiki/APMC.png)

### Project Description

A UAV can be controlled well with traditional RC communication, but also with its distance limited. Here we use companion computer(BPI-M2 or Odroid, which is a single board computer that can be used on UAV) to control Pixhawk directly, and then companion computer get feedback and data from it. As the companion computer is a whole functional computer, the data it received can be stored or send to server through 4G LTE dongle, and that's how we break the limit of distance in RC.

### Key Word

- [Dronekit](http://python.dronekit.io/about/overview.html)
- [Mavlink](https://github.com/mavlink/mavlink/)
- Pixhawk
- Companion computer
- Network communication
- 4G LTE
- Server/Data platform

### Connection

**Network connection** through 4G could be very unstable, and IP address of every UAV will be changed when it's going into a new cellular network. We can't locate the IP address of UAV, but the IP address of server is unchangeable. So, companion computer on each UAV send it's data(including IP, UAV state, location, ......) to server through 4G LTE dongle continuously.

**Network delay** is always a problem and it's more important for UAV control. Real-time control via network requires good network condition, as to 4G LTE, it's hard to promise that network could always be that good. Instead, mission control is much better in this way. Every time UAV requests the server, it gets a mission(a list of commands) from server and then goes its way. Users care about what mission to give next or terminating current mission, most of time users only need to wait and see the data sent from UAV.

**Mavlink connection** is the recommended way to establish communication between Pixhawk and companion computer. That is, through single board computer like BPI-M2 we can order UAV to take off and go wherever we want it to go without radio remote controller, and of course the companion computer go with Pixhawk. We use Dronekit - a official Mavlink library - to develop most of functions in project APMC.

### Platform

The idea is, we build a platform(server) to collect data from all UAVs and then give missions back to them. The most important thing of this platform is how to make use of data and interact with users. Users should be able to see their UAVs' status on the platform once their UVAs are online.

[To be continue]

Any questions? Email CCharlieLi(ccharlieli@live.com)