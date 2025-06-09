# Enable passwordless login
1. Create a new group called `nopasswdlogin`:
```bash
sudo groupadd -r nopasswdlogin
```
2. Add the user to the group:
```bash
sudo gpasswd -a <username> nopasswdlogin
```
3. Remove the password from the user:
```bash
sudo passwd -d <username>
```
4. Edit `/etc/passwd`, remove 'x' in password field for the user in question (so that it's actually empty):
```bash
sudoedit /etc/passwd

    # From this:
    <username>:x:1003:1003:x:/home/<username>:/usr/bin/bash
               ^

    # ...to this:
    <username>::1003:1003:x:/home/<username>:/usr/bin/bash
```
Thanks to [tpecar](https://github.com/sddm/sddm/issues/751#issuecomment-847347450) for figuring this out.

5. Add the following lines to `/etc/pam.d/sddm` (make sure not to duplicate lines):
```bash
sudoedit /etc/pam.d/sddm

    # Add this to the beginning of the file:
    #%PAM-1.0
    auth        sufficient  pam_succeed_if.so user ingroup nopasswdlogin
    auth        include     system-login
```

The theme should now hide the password input if you select the user. You can test this by running `./test`.

## Extract frame from video
```bash
ffmpeg -i in.mp4 -vf "select=eq(n\,34)" -vframes 1 out.jpg
```
This will extract the first frame from the video and save it as an image. You can then use it as the <a href="https://github.com/uiriansan/SilentSDDM/wiki/Options#animatedbackgroundplaceholder">animated-background-placeholder</a>.