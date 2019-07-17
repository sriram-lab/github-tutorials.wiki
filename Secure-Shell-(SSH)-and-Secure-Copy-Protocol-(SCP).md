This section covers logging onto remote machines using SSH and transferring files between your local and remote machines using SCP.

### What is SSH?
SSH is a program that enables you to connect your local machine to a remote machine. This connection will allow you to transfer files between two machines and execute commands in the remote.

#### Installing SSH
To install SSH for both client and server side, type in the following command:

```
sudo apt-get install openssh-client
sudo apt-get install openssh-server
```

To see if the installation was successful, you should type in the following command to determine if it was a successful installation and activation:

` sudo systemctl status ssh `

If you find that `ssh` is installed, but is not active on your machine, you can start the ssh server by typing in the following comand:

`sudo systemctl start ssh

#### Generating your SSH keys
Before we can log onto a remote machine, we should set up our SSH keys. These are a secure way of logging onto a remote device with SSH than using a password.

Generating a key pair provides you with two strings of characters:
  * A public key, that you should place on a server
  * A private key, that you should use to unlock the server from a local machine

To generate your keys:
1. Type in the following command to start the key generation prompt:

` ssh-keygen -t rsa`

2. Once you've entered this command, you can follow the next prompt shown below:

`Enter file in which to save the key (/home/demo/.ssh/id_rsa):` 

The path in parentheses is the default path where the key will be saved in if you don't specify a specific place to store your keys.

3. Finally, we can set a password for your key, providing another layer of security. The prompt will look something like this:

`Enter passphrase (empty for no passphrase):`

You have created your key! Next, we will place the key on the server we want to use.

#### Copy the public key to the remote device and logging onto a remote machine

1. To copy the public key into the new machine, we can use the `ssh-copy-id` command. To use this command, you will need to know the user name you want this key associated with, and the IP address of the remote machine. 

*Note*: I used the localhost IP address as an example in the following code. If you actually try to log on using this IP address, you will return an error.

`ssh-copy-id name@127.0.0.1`

You should pull up a message that will ask you to continue connecting to the machine. Continue to follow the prompts to finish the transfer.  

2. Finally, to log onto the remote machine, you can type in the command with the following format:

`ssh remote_user@remote_ip_address`

We're done! Happy ssh-ing.

### Resources
  * [How To Use SSH to Connect to a Remote Server in Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-use-ssh-to-connect-to-a-remote-server-in-ubuntu)
  * [How to Enable SSH on Ubuntu 18.04](https://linuxize.com/post/how-to-enable-ssh-on-ubuntu-18-04/)
