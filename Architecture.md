The setup for MAEVR consists of server and client components. The client has two modes. "Static Mode" doesn't interface with the server and begins when the user presses a play button. This mode also streams an mp3 of the song. "Live Mode" waits for a signal to begin so that all clients are synchronized to within (ideally) a few seconds. This mode depends on the server outlined below and is currently initiated by appending #live to experience URL.

# Server

The live server is hosted at Heroku on a node in Europe—the closest node to Israel. The codebase is written in node.js and is currently hosted at BitBucket for privacy. The URL is [maevr.herokuapp.com](http://maevr.herokuapp.com/). Hitting it directly will just redirect to the normal client page.

The only function of the server is to trigger a start event on clients connected for a live performance. It provides a simple interface to send that event. To handle more than 250 people, the server will require additional Heroku "dynos" at a small cost. These are very easy to spin up and down, which can happen immediately before an event.

When an event is not happening, there's no reason for this server to be active.

# Client

Client code is hosted on GitHub Pages for easy development and deployment. Privacy isn't really an issue because all of the assets would be public, anyway.


# URLS

* http://maevr.vertigomusic.com/

  Defaults to either static or live mode depending on a setting in`index.html`.

* http://maevr.vertigomusic.com/#static
  
  Always shows the static site regardless of the default.

* http://maevr.vertigomusic.com/static

  Secondary redirect to the above.

* http://maevr.vertigomusic.com/#live

  Always shows the live site regardless of the default.

* http://maevr.vertigomusic.com/live

  Secondary redirect to the above.

* http://maevr.herokuapp.com/

  Websocket and admin server, not visible to users.