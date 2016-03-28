# Architecture Notes

The setup for MAEVR consists of server and client components. The client has two modes. "Static Mode" doesn't interface with the server and begins when the user presses a play button. This mode also streams an mp3 of the song. "Event Mode" waits for a signal to begin so that all clients are synchronized to within (ideally) a few seconds. This mode depends on the server outlined below and is currently initiated by appending #live to experience URL.

## Server

The event server is hosted at Heroku on a node in Europe—the closest node to Israel. The codebase is written in node.js and is currently hosted at BitBucket for privacy. The URL is currently [maevr.herokuapp.com](http://maevr.herokuapp.com/). Users won't access this directly, so there isn't really a reason to have a custom URL. Hitting it directly can just redirect to the normal client page.

The only function of the server is to trigger a start event on clients connected for a live performance. It provides a simple interface to send that event. To handle 600 people, the server will probably require additional Heroku "dynos" at a small cost. These are very easy to spin up and down, which can happen immediately before the event.

When an event is not happening, there's no reason for this server to be active.

## Client

Client code is currently hosted on GitHub Pages for easy development and deployment. Privacy isn't really an issue because all of the assets would be public, anyway. GitHub is robust enough to host the final version, and could be made even more reliable by using a free CDN service like CloudFlare.

The client is currently visible at [maevr.objectnormal.com](http://maevr.objectnormal.com/) and defaults to "Static Mode". Event mode is currently accessed at [maevr.objectnormal.com/#live](http://maevr.objectnormal.com/#live), but that is flexible.

## URLS

Having a custom domain for the experience offers a lot more flexibility because the ability to use subdomains makes using CloudFlare and GitHub Pages more straightforward.

It would certainly be possible to host the client side of the experience at any address. However, this would add an extra step to deployment (GitHub Pages deploys automatically) and if that server wasn't set up with a CDN, users (especially in other parts of the world) could see a performance hit.

Redirecting to these URLs from a vanity address, though, is fine. Embedding may be an issue because of cross-origin security limitations in WebGL when textures are hosted on a different domain than the one currently being viewed.

## Services

The current/proposed architecture uses Heroku for the clock-syncing server and GitHub Pages for the client. CloudFlare would be the recommended CDN, and Hover the recommended domain provider for a custom domain. Object Normal can set this up end to end and hand over the accounts.

Vanity URLs (like vertigomusic.com/maelive ) could be redirected to URLs like maevr.com and maevr.com/#live on the Vertigo end.