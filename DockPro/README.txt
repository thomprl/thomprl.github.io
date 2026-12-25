DOCK PRO
========

Try it now
  Unzip the folder and double-click index.html.

Host it
  1. Copy the whole dock-pro folder to any web server. Keep the folder
     layout: index.html needs the lib and fonts folders beside it.
  2. Open http(s)://your-server/dock-pro/ in a browser.

What the server needs
  Only the ability to serve static files (IIS, Apache, Nginx, Azure
  Static Web Apps, Amazon S3, GitHub Pages).
  No database, no server code, no build step, no internet access.
  The server should send .woff2 files as font/woff2. If it does not, the
  game still runs, in a plainer font. (Older IIS needs that MIME type added.)

IBM i HTTP Server (Apache)
  Put the folder in the IFS, for example /www/dockpro/htdocs/dock-pro
  Transfer the files in BINARY so nothing is converted to EBCDIC.
  The user profile the server runs under (normally QTMHHTTP) needs *RX to the folders and
  *R to the files.

What players need
  A current Chrome, Edge, Firefox or Safari with hardware acceleration
  (WebGL) on. Computers, tablets and phones all work.

Good to know
  - High scores, the music setting and a custom logo are saved in each
    player's own browser. Nothing is sent to the server.
  - The PFG logo is built into index.html.
  - Get marketing's approval before putting the logo on a public site.

Files
  index.html          the whole game, readable and editable
  lib/three.min.js    3D library, three.js 0.160.0 (MIT license)
  fonts/              Barlow and Barlow Condensed (SIL Open Font License)
  licenses/           license text for the above
