[Install SSHD](http://cygwin.wikia.com/wiki/Sshd)
http://www.howtogeek.com/howto/41560/how-to-get-ssh-command-line-access-to-windows-7-using-cygwin/

```
C:\Cygwin\setup.exe -R C:\Cygwin -P openssh -P cygrunsrv

*** Info: StrictModes is set to 'yes' by default.
*** Info: This is the recommended setting, but it requires that the POSIX
*** Info: permissions of the user's home directory, the user's .ssh
*** Info: directory, and the user's ssh key files are tight so that
*** Info: only the user has write permissions.
*** Info: On the other hand, StrictModes don't work well with default
*** Info: Windows permissions of a home directory mounted with the
*** Info: 'noacl' option, and they don't work at all if the home
*** Info: directory is on a FAT or FAT32 partition.
*** Query: Should StrictModes be used? (yes/no)


*** Query: Do you want to use a different name? (yes/no) no
*** Query: Create new privileged user account '<computername>\cyg_server' (Cygwin name: 'cyg_server')? (yes/no)

echo AllowGroups anonymine >> /etc/sshd_config


csih_create_unprivileged_user


#/bin/bash
# /usr/bin/ssh-host-config
CSIH_SCRIPT=/usr/share/csih/cygwin-service-installation-helper.sh
# List of apps used.  This is checkad for existance in csih_sanity_check
# Don't use *any* transient commands before sourcing the csih helper script,
# otherwise the sanity checks are short-circuited.
declare -a csih_required_commands=(
  # Own dependencies
)
csih_sanity_check_server=yes
source ${CSIH_SCRIPT}
csih_select_unprivileged_username anonymine
csih_create_unprivileged_user anonymine

mkpasswd -l anonymine >> /etc/passwd






net start sshd
```
