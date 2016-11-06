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

Run `sudo gedit /etc/security/access.conf` and add the following lines to the end of the file:
```
+ : anonymine : ALL
- : ALL : ALL EXCEPT LOCAL
```
(Replace `anonymine` with the username you will choose.)

Then run `sudo gedit /etc/pam.d/sshd` and replace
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