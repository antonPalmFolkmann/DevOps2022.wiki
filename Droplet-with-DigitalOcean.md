Dependencies:
- Git
- Make
- Docker
- Go (snap install go)
- Snap
- GCC (C compiler)
- (Docker setup: https://github.com/itu-devops/lecture_notes/blob/master/sessions/session_02/README_PREP.md#docker)
- Network tab: floating ip

## Login:
If you do not have `ssh keys installed, install them for Linux with:

`ssh-keygen`

For macOS use:

'ssh-keygen -t rsa'

A message comes up to ask which folder to install the keys in, pass-phrase and repeat pass-phrase. Just press enter 3 times.
Connect to Droplet with the command:

`ssh-copy-id root@159.65.57.135`

Now, the Droplet asks for the password. Enter this. You should be in.