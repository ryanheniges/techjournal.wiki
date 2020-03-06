# Ryan's Privacy Technology Research and Prototype Proposal
[SSHFS](https://github.com/libfuse/sshfs) is an Open Source client that allows for mounting a remote filesystem over SSH. SSHFS does not need to be installed on the server, the client with SSHFS just needs an SSH connection to the server.
* https://linuxize.com/post/how-to-use-sshfs-to-mount-remote-directories-over-ssh/

## Overview
(In my original project proposal, I aimed to mount a share from fs01, but in application this is intended for mounting a share on a linux device, so I’m using a share on my ubuntu-wan).
For this first project, I plan to research SSHFS and install it on client systems such as Ubuntu and Windows 10. I will be using the ubuntu-wan box for the device that the file share exists on, and my goal is to dive into the differences between mounting the File Share on Windows and Linux. The diagram below outlines the SSH connections between the source of the file share (xubuntu-wan) and the two test machines (xubuntu-lan) and (wks-sec440).

[[https://user-images.githubusercontent.com/55116641/76043957-f4e0f180-5f26-11ea-96b5-b11db9bcd144.png]]

## References
https://github.com/billziss-gh/sshfs-win
https://github.com/libfuse/sshfs
https://github.com/billziss-gh/winfsp/wiki
https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh

# Build Procedures
## Remote File Share
* Hostname: xubuntu-wan
* IP: 10.0.5.33

 Since SSHFS uses SSH for mounting the remote file share, as long as the host with the file share on it can accept SSH connections, there is no configuration needed on the 'server' side.

## Ubuntu
* Hostname: xubuntu-lan
* IP: 10.0.5.6

Since SSHFS mounts the remote file share using SSH, you should initially confirm the SSH connection to the remote device.
<pre> ssh champuser@10.0.5.33 </pre>

### Installing SSHFS
<pre>sudo apt update
sudo apt install sshfs
</pre>

### Mounting File Share
On xubuntu-lan, create a directory where the remote file share will be mounted to:
<pre>champuser@xubuntu-lan:~$ pwd
/home/champuser
champuser@xubuntu-lan:~$ mkdir ./champuserremote
</pre>

Then, run the following sshfs command to mount a remote directory:
<pre>champuser@xubuntu-lan:~$ sshfs champuser@10.0.5.33:/home/champuser /home/champuser/champuserremote
champuser@10.0.5.33's password:
champuser@xubuntu-lan:~$
</pre>
Note: we are mounting the home directory of 'champuser' on the remote device, but we can mount any existing file on the remote directory using the above command, but with: champuser@10.0.5.33:/home/champuser/_existingdirectory_

Changes in /home/champuser/champuserremote will now copy over to /home/champuser on xubuntu-wan via SSH.

### Permanent mounting
To mount permanently, add the mounting command to /etc/fstab file

<pre>sudo vim /etc/fstab
</pre>

At the bottom, add:

<pre>sshfs#champuser@10.0.5.33:/home/champuser /home/champuser/champuserremote
</pre>


## Windows 10
* Hostname: wks-sec440
* IP: 10.0.5.201

### Installing Windows File System Proxy
A prerequisite for SSHFS-WIN is a program called [WinFsp 2020](https://github.com/billziss-gh/winfsp/releases/tag/v1.6), which is a tool that is used for developing and using file systems on Windows.

### Installing SSHFS-WIN
Install using the MSI from [here](https://github.com/billziss-gh/sshfs-win/releases).

### Mounting File Share
To mount a remote file share, go to Windows file explorer, right click on PC and select 'Map network drive...'

![](https://user-images.githubusercontent.com/55116641/76046484-08dc2180-5f2e-11ea-9f9f-f1330e10fd43.PNG))

Select a letter for the remote drive to use, and then in the folder field, enter:
<pre>
\\sshfs\champuser@10.0.5.33
</pre>

NOTE: As with SSHFS on Ubuntu, we should be able to mount any existing file on the remote directory using the following syntax for the file path: \\sshfs\champuser@10.0.5.33[\_existingdirectory_]

However, this function does not appear to be functioning in the current release: https://superuser.com/questions/1423371/sshfs-remote-directory-mounting-syntax

![](https://user-images.githubusercontent.com/55116641/76046489-0aa5e500-5f2e-11ea-8189-32637181996a.PNG)

Changes in Z: will now copy over to /home/champuser on xubuntu-wan via SSH.
