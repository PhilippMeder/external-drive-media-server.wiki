**This guide is for Linux!**

### Setting up Samba

Install Samba with:

```bash
sudo apt install samba
```

For this example, we have mounted our destination for the data storage to `/mnt/nas`.
You may replace this path with whatever path you prefer.
We will create:

1. A shared directory everybody can access and share data.
2. A user directory where users can store their personal data.
3. A media directory everybody can access but which is read-only.

Add the following configuration to `/etc/samba/smb.conf` (ensure you have the right permissions to change the file, e.g. using `sudo`):

```ini
[shared]
   path = /mnt/nas/shared
   browseable = yes
   read only = no
   guest ok = no
   create mask = 0666
   directory mask = 0777
   valid users = @users

[users]
   path = /mnt/nas/users
   browseable = yes
   read only = no
   guest ok = no
   create mask = 0660
   directory mask = 0770
   valid users = @users

[media]
   path = /mnt/nas/media-library
   browseable = yes
   read only = yes
   guest ok = yes
```

Make sure those three subdirectories exist and have the correct permissons (using `chmod`, `chown` and `chgrp`).

### Adding Users

Samba needs local Linux users[^1].
Usually you have at least one local user, e.g. *MAIN*.
You may directly set at Samba password for this user and ensure that this user belongs to thre group *users*:

```bash
sudo smbpasswd -a MAIN
sudo adduser MAIN users
```

If you want to create more users, you have to call

```bash
sudo adduser USERNAME
```

or, if you want minimal pollution of your system:

```bash
sudo adduser --no-create-home --disabled-password --disabled-login USERNAME
```

Then, again, set the password and correct group:

```bash
sudo smbpasswd -a USERNAME
sudo adduser USERNAME users
```

You should create a subdirectory `/mnt/nas/users/USERNAME` for each user with the correct permissons.

### Permissons

Ensure the directories have the correct Writing/Reading/eXecuting permissons using `chmod`.
For example, `/mnt/nas/shared` should have "wrx" for owner and group and (if you want that) "rx" for others.
The personal directories `/mnt/nas/users/USERNAME` should only have "wrx" for the owner, but either "rx" or no rights for group and others.

Ensure that group and user are correctly set for each directory using `chown`.

[^1]: If you Samba Active Directory, you don't need local Linux users. Instead you may add a Samba user with `samba-tool user add USERNAME`.
