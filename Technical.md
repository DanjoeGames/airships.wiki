## Client
### Host - [Electron][4]
* Can develop in browser too
* Can run as desktop app
* Can use do hot reload
* Only have to support Chromium

### Engine - [PixiJS][1]
* Lots of good stuff out of the box

### UI - [React][3]
* Component hierarchy is ideal
* Can render as html overlaying rendering area

## Server
### Node.js
* Deals well with realtime programming
* Can share modules between client/server

### Communication - [socket.io][5] 
* Plays well with node
* Simple API
* Handles reconnection nonsense
* Can use engine.io for performance tweaking

### State - [Redux][2]
* Makes save/load easy
* Controllable/injectable state is ace

## Build
* [Webpack][6] - Modules / Reload ([Boilerplate][7])
* [Babel][11] - ES6/JSX
* [Gulp][8] - General task runner
* [Nodemon][9] - Node server reload (dev)
* [pm2][10] - Node server keep up (prod)

[1]: http://www.pixijs.com/
[2]: http://redux.js.org
[3]: http://facebook.github.io/react
[4]: http://electron.atom.io/
[5]: http://socket.io
[6]: https://webpack.github.io/
[7]: https://github.com/chentsulin/electron-react-boilerplate
[8]: https://gulpjs.com
[9]: https://github.com/rem/nodemon
[10]: http://pm2.keymetrics.io/
[11]: http://babeljs.io