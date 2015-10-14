WebSocket monitor is a Firefox extension that can be used to monitor WebSocket connections in Firefox. It allows to inspect all data sent and received.

* WebSocket monitor requires a platform support that isn't part of any standard release channel yet. You need to either manually apply patches from [bug 1203802](https://bugzilla.mozilla.org/show_bug.cgi?id=1203802) and build your own Firefox or download provided try builds, see [releases](https://github.com/firebug/websocket-monitor/releases).

# Features
* Displaying Web Sockets frames (both sent and received)
* Inspection of frame payloads and meta data.
* Filtering of displayed frames
* Get summary data
* Support for standard developer tools themes (Light, Dark and Firebug).

Are you missing a feature? Create [a report](https://github.com/firebug/websocket-monitor/issues).

![socket io](https://cloud.githubusercontent.com/assets/37785/10099222/d7392a48-6387-11e5-89a8-1cd7c8ed8393.png)

![wsm-light-theme](https://cloud.githubusercontent.com/assets/37785/10246266/f8500e76-690f-11e5-8864-74c21c71f5b1.png)

# Start With WebSocket Monitor
When you open developer Toolbox (press F12) you should see a new `Web Sockets` panel. Select the panel and open e.g. this simple [test page](http://janodvarko.cz/test/websockets/). Initiate a web socket connection on the page and see list of frames appearing in the panel.
