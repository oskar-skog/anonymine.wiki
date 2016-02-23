Anonymine on mobile platforms
=============================

I might consider learning Kivy and create a new interface, but until then if ever,
mobile platforms don't appear to have a Python interpreter nor curses library.

However, they do have SSH terminals and Anonymine does work on platforms that do have SSH servers.


SSH terminals
-------------

- On Android: [ConnectBot](
    https://play.google.com/store/apps/details?id=org.connectbot
  ) with [Hacker's Keyboard](
    https://play.google.com/store/apps/details?id=org.pocketworkstation.pckeyboard
  ) is excellent.  You can try the demo by connecting to `anonymine@62.72.235.216:2222`
  (the password is 'anonymine').
- On iOS: Serverauditor works well, except for a minor bug (similar to the one in Shellinabox)
  You can try the demo by creating a new host with: `62.72.235.216` as host, `2222` as port and
  `anonymine` as both username and password.
- On Windows Phone: "The SSH Client" exists and maybe some day, PuTTY.

**Notice**: On unix, you don't see stars when you type your password.


Setting up the server
---------------------

On a unix machine, this is piece of cake.  Just crate a new user with Anonymine as the login shell and
allow remote access to this account.

TODO: Concrete instructions for Mac OS X, Ubuntu and Mint.

Windows/Cygwin might be problematic.  TODO: Investigate


Demo
----

`ssh://anonymine@62.72.235.216:2222` with password `anonymine`.

`http://62.72.235.216:8080` with username and password `anonymine`.