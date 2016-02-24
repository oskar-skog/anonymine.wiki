Anonymine on mobile platforms
=============================

I might consider learning Kivy and create a new interface, but until then if ever,
mobile platforms don't appear to have a Python interpreter nor curses library.

However, they do have SSH terminals and Anonymine does work on platforms that do have SSH servers.


SSH terminals
=============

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
=====================

On a unix machine, this is piece of cake.  Just crate a new user with Anonymine as the login shell and
allow remote access to this account.


TODO: Mac OS X, Cygwin

Linux Mint and Ubuntu
---------------------

Obviously, you begin with installing the game.
```
sudo apt-get install git
git clone https://github.com/oskar-skog/anonymine.git
cd anonymine
./configure
make
sudo make install
```

The SSH server doesn't come pre-installed on Mint and Ubuntu.  
**WARNING**: The SSH server will start immediately after installation
and the default configuration allows access to everyone (except root).
```
sudo apt-get install openssh-server
```

I would recommend that you now edit `/etc/security/access.conf` and `/etc/pam.d/sshd`
to prevent unwanted logins.

`sudo gedit /etc/security/access.conf` and add the following lines to the end of the file:
```
+ : anonymine : ALL
- : ALL : ALL EXCEPT LOCAL
```
Replace `anonymine` with the username you will choose.

`sudo gedit /etc/pam.d/sshd` and replace
```
# Uncomment and edit /etc/security/access.conf if you need to set complex
# access limits that are hard to express in sshd_config.
# account  required     pam_access.so
```
with
```
# Uncomment and edit /etc/security/access.conf if you need to set complex
# access limits that are hard to express in sshd_config.
account  required     pam_access.so
```

To add an account for playing Anonymine remotely run
```
sudo adduser --shell /usr/local/games/anonymine --ingroup games --no-create-home anonymine
```
Replace `anonymine` with the username you choose.

**Notice**: You can't add a user with an empty password, but you can choose a really simple one.


Demo
====

`ssh://anonymine@62.72.235.216:2222` with password `anonymine`.

`http://62.72.235.216:8080` with username and password `anonymine`.