# ssh
## What is it for?
`ssh` is used to access Alienware and Zotac remotely. Currently there is an external IP address assigned by eduroam for each of the machines. To find out the IP address of the machine, use command:
```
ifconfig
```
It should be listed as 'inet addr' under the wifi connection.
## Connecting remotely
```
ssh -X conditionalstudio@<inet_addr>
```
-X option enables commands such as `imgcat` which can be used to display images on the remote terminal. `imgcat` needs to be installed on the remote machine however. To use `imgcat`, download and install [iTerm2](https://www.iterm2.com/) on MacOS. Then, iTerm2 -> Install Shell Integration.

# tmux
## What is it for?
`tmux` is a screen multiplexer. One critical function of tmux for MI_REAS `tmux` has been to keep the terminal open and the jobs running even after exiting out of remote access `ssh`.