WebSocket monitor is an extension to Firefox developer tools that can be used to monitor WebSocket connections in Firefox. It allows inspecting all data sent and received.

[Download](https://github.com/firebug/websocket-monitor/releases)

[Test Page](http://janodvarko.cz/test/websockets/)

### Prerequisites

* WebSocket Monitor requires Firefox; currently, versions 44 to 56 are supported.

# Features
* [Frame Inspection](https://github.com/firebug/websocket-monitor/wiki#frame-inspection)
* [Frame Filtering](https://github.com/firebug/websocket-monitor/wiki#frame-filtering)
* [Summary Data](https://github.com/firebug/websocket-monitor/wiki#summary-data)
* [Themes](https://github.com/firebug/websocket-monitor/wiki#themes)
* [Table and List Perspectives](https://github.com/firebug/websocket-monitor/wiki#table-and-list-perspectives)
* [Inline Data Preview](https://github.com/firebug/websocket-monitor/wiki#inline-data-preview)
* [Pause Monitoring](https://github.com/firebug/websocket-monitor/wiki#pause-monitoring)

WebSocket Monitor can be used to track any WS connection, but following protocols have an extra support:
* [Socket.IO Support](https://github.com/firebug/websocket-monitor/wiki#socketio-support)
* [SockJS Support](https://github.com/firebug/websocket-monitor/wiki#sockjs-support)
* [JSON Support](https://github.com/firebug/websocket-monitor/wiki#json-support)
* [WAMP Support](https://github.com/firebug/websocket-monitor/wiki#wamp-support)
* [MQTT Support](https://github.com/firebug/websocket-monitor/wiki#mqtt-support)

Are you missing a feature? Create [a report](https://github.com/firebug/websocket-monitor/issues).

## Start With WebSocket Monitor
When you open Firefox developer Toolbox (press F12) you should see a new `Web Sockets` panel. Select the panel and open e.g. this simple [test page](http://janodvarko.cz/test/websockets/). Initiate web socket connection on the page and see list of frames appearing in the panel.

![wsm](https://cloud.githubusercontent.com/assets/37785/10535601/770dcd96-73e4-11e5-936d-1d0460c02f0d.png)

## Frame Inspection
It's possible to inspect all sent and received WS frames. The extension visualizes frame meta data as well as the payload.

* Select a frame in the list of frames
* All details are displayed on the right side

![wsm3](https://cloud.githubusercontent.com/assets/37785/10535661/e7d3f30c-73e4-11e5-92fe-fb86a2fc645b.png)

## Frame Filtering
The extension allows simple filtering of frames. It's possible to filter the list of frames using a keyword. Only frames that contains the keyword in the payload are displayed.

![wsm2](https://cloud.githubusercontent.com/assets/37785/10535628/a774e9ec-73e4-11e5-9bfb-da2e970a1371.png)

## Summary Data
There is a quick summary displayed at the bottom of the frame list.

* Number of frames in the list
* Total size of transferred payload
* Total time since the first frame

![wsm5](https://cloud.githubusercontent.com/assets/37785/10535702/56420c16-73e5-11e5-866f-30249c3182ff.png)

## Themes
Both built-in DevTools themes (Dark and Light) are supported. If you have [Firebug 3](https://github.com/firebug/firebug.next/releases) (aka Firebug.next) installed you can also use Firebug theme.

* Firebug Theme
* Light Theme
* Dark Theme

![wsm6](https://cloud.githubusercontent.com/assets/37785/10535725/88c22b4e-73e5-11e5-8b96-a4fd81077ffa.png)

![wsm](https://cloud.githubusercontent.com/assets/37785/10535601/770dcd96-73e4-11e5-936d-1d0460c02f0d.png)

![wsm7](https://cloud.githubusercontent.com/assets/37785/10535735/a2e5e628-73e5-11e5-949f-395fce7f7560.png)

## Socket.IO Support
[Socket.IO](http://socket.io/) library has an extra support. Payload of all frames is parsed and visualized as an expandable tree.

* Select a frame generated using Socket.IO
* Check out the Socket.IO side-bar

![wsm8](https://cloud.githubusercontent.com/assets/37785/10535820/56a25002-73e6-11e5-866f-d4658249fb3e.png)

## SockJS Support
[SockJS](https://github.com/sockjs) library is also supported. Payload of all frames is parsed and visualized as an expandable tree.

* Select a frame generated using SockJS
* Check out the SockJS side-bar

![wsm-sockjs](https://cloud.githubusercontent.com/assets/37785/10789894/6e613ea8-7d80-11e5-95fb-c193a3280c47.png)

## JSON Support
If the frame payload is formatted as pure JSON the monitor shows a side panel that visualizes it as an expandable tree (similarly to how Socket.IO and SockJS data are displayed).

## WAMP Support
[WAMP](http://wamp-proto.org/) (Web Application Messaging Protocol) is also supported. Payload of all WAMP frames is parsed and visualized as an expandable tree in WAMP side panel.

* Select a frame using WAMP protocol
* Check out the WAMP side-bar

## MQTT Support
[MQTT](http://mqtt.org/) is also supported. Binary payload of all MQTT frames is parsed and visualized as an expandable tree in MQTT side panel.

## Table and Chat Perspectives
There are two ways how to visualize frames. Apart from the tabular view (see screenshots above) there is also a Chat view that uses well know 'user-chat' approach (used in various messengers).

![wsm9](https://cloud.githubusercontent.com/assets/37785/10535902/1265a442-73e7-11e5-817b-a8cbac277c9a.png)

## Inline Data Preview
The List perspective offers also an inline data preview. You don't have to always select the frame and go to the side bar, just open the data directly in the frame.

![wsm10](https://cloud.githubusercontent.com/assets/37785/10535939/77f1d84e-73e7-11e5-8e60-18b8ed09773b.png)

## Pause Monitoring
It's possible to pause/unpause monitoring of frames. Just click Pause button that is available on the toolbar within the WebSockets panel.

