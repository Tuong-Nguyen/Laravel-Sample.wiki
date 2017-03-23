### Install **Virtualbox 5.1** https://www.virtualbox.org/wiki/Downloads (or VMWare or Parallels)
### Install **Vagrant** https://www.vagrantup.com/downloads.html
### Install The Homestead Vagrant Box, open `cmd`, type

> vagrant box add laravel/homestead

#### Go to folder that you use as 'home' directory, clone the Official Laravel Repository onto your computer 

> cd D:\Homestead

> git clone https://github.com/laravel/homestead.git

### From `homestead` folder, create the `Homestead.yaml` configuration file

> init.bat

### Configure the `Homestead.yaml`

#### Setting Your Provider

> provider: virtualbox

#### Configuring Shared Folders

> folders:

> map: D:\Projects\Telkomsel\Development\Code

> to: /home/vagrant/Code

#### Map the site

> sites:

> map: telkomsel.com

> to: /home/vagrant/Code/telkomsel/public

#### ssh-keygen is included with msgit:
Run git bash command and run: ssh-keygen to generate ssh key

> ssh-keygen

#### Another way: Use PuttyGEN to generate ssh key, export public and private key, setting ssh

> authorize: D:\Projects\Telkomsel\Development\ssh\id_rsa.pub

> keys:

>    D:\Projects\Telkomsel\Development\ssh\id_rsa

### Edit hosts file (C:\Windows\System32\drivers\etc\hosts)

> 192.168.10.10  telkomsel.com

### Launching Vagrant box

> vagrant up

### Launch homestead box on Virtualbox (box virtual disk is located at C:\Users\<Your-Username>\.vagrant.d\boxes\laravel-VAGRANTSLASH-homestead\2.0.0\virtualbox)

> Username / password : vagrant / vagrant

### Use composer create project

> composer create-project laravel/laravel telkomsel --prefer-dist

### Access your site, browse to

> http://telkomsel.com

![laravel_browse](https://gitlab.tma.com.vn/uploads/nerd/research/6b720eccff/laravel_browse.jpg)

**References:**
- https://laravel.com/docs/5.4/homestead
- https://scotch.io/tutorials/getting-started-with-laravel-homestead

### Trouble shooting
#### "Vagrant up" is halting at SSH
Root cause: The virtual machine does not boot up.
Action:
* Kill all VirtualBox processes
* Open Virtual box
* In the Network section of the virtual machine, set "Connect" for NAT network
* Start the virtual machine
* Try "vagrant up" again.

#### "Vagrant up" error with invalid tab characters
Root cause: the homestead.yaml file contains tab characters which is invalid.
Solution:
* Replace tab characters with spaces.

#### "nmp install" fails on Windows 10
Root cause: symbolic link cannot be created on Windows OS
Solution:
* Run "vagrant up" in cmd which is launched with "Administration" priviledge