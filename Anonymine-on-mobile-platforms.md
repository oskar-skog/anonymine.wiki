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
  ) is excellent.  You can try the demo by connecting to 'ssh://anonymine@anonymine-demo.oskog97.com:2222'
  (the password is 'anonymine').
- On iOS: Serverauditor works well, except for a minor bug (similar to the one in Shellinabox)
  You can try the demo by creating a new host with: 'anonymine-demo.oskog97.com' as host, '2222' as port and
  `anonymine` as both username and password.
- On Windows Phone: "The SSH Client" exists and maybe some day, PuTTY.

**Notice**: On unix, you don't see stars when you type your password.


Demo
====

ssh://anonymine@anonymine-demo.oskog97.com:2222 with password 'anonymine'.

[Test a demo of Anonymine in your browser. Password is 'anonymine'](http://anonymine-demo.oskog97.com:8080/)
(notice that unixen **completely** hide the password as you type it)


Setting up the server
=====================

On a unix machine, this is piece of cake.  Just create a new user with Anonymine as the login shell and
allow remote access to this account.

To play Anonymine remotely, you need to know:
- the [IP address](https://www.whatismyip.com/)
- port (**22**)
- username (you choose this yourself)
- password (you choose this yourself)

If you're on NATed network (if you don't know, you probably are), you need to use port forwarding.  
Login on the router ([username admin, password admin](http://192.168.1.1/)), find the right page
and add port 22->port 22 on your local IP (192.168.x.x).  You should find your local IP either on the
router's configuration pages or in the computer's network settings.


Linux Mint and Ubuntu
---------------------

###Install the game.
```
sudo apt-get install git
git clone https://github.com/oskar-skog/anonymine.git
cd anonymine
./configure
make
sudo make install
```

###Install SSHD
The SSH server doesn't come pre-installed on Mint and Ubuntu.  
**WARNING**: The SSH server will start immediately after installation
and the default configuration allows access to everyone (except root),
so we'll stop it until we have it configured properly.
```
sudo apt-get install openssh-server; sudo /etc/init.d/ssh stop
```

###Fix the configuration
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

###Add a specialized account
To add an account for playing Anonymine remotely run
```
sudo adduser --shell /usr/local/games/anonymine --ingroup games --no-create-home anonymine
```
Replace `anonymine` with the username you choose.

**Notice**: You can't add a user with an empty password, but you can choose a really simple one.

And don't forget to start the SSH daemon:
```
sudo /etc/init.d/ssh start
```

Mac OS X
--------

TODO


Cygwin/Windows
--------------

TODO


