This page describes the project's [Vagrant](https://www.vagrantup.com) environment.

## Virtualization primer

If you are unfamiliar with virtualization and what it offers, the following resources might be a good place to start before reading ahead:

- [Why is virtualization useful?](https://www.virtualbox.org/manual/ch01.html#idp46854852655952)
- [Why Vagrant?](https://docs.vagrantup.com/v2/why-vagrant/index.html)

## `Vagrantfile`

The `Vagrantfile` is the single file that contains all of the details of the Vagrant setup for the project. This file defines each of the available Virtual Machines (VMs), their names, what operating system (called "box") it should use, what steps should be performed when starting it (called provisioning, e.g. installing software dependencies), and what resources the host machine should offer to it.

The project includes a [Vagrant multi-machine environment][Vagrant] to model the topology of the ROV. As such, the `Vagrantfile` defines six virtual machines (VMs):

- `rasprime`
- `topside`
- `picamera1`
- `picamera2`
- `picamera3`
- `picamera4`

## Working with Vagrant

Before working with Vagrant, make sure you have the following installed:

- [VirtualBox](https://www.virtualbox.org/manual/ch01.html#intro-installing)
- [Vagrant](https://docs.vagrantup.com/v2/installation/index.html)

Note that installing Vagrant 1.8.x or newer will install VirtualBox for you if you do not have VirtualBox installed.

You need to have both installed before running any of the commands below will work.

To familiarise yourself with Vagrant, have a read through the [Getting Started](https://docs.vagrantup.com/v2/getting-started/) section from the Vagrant website. Vagrant has a lot of features, but only a subset of them are used in this project. 

You can see the list of VMs defined and their current status by running:

```
vagrant status
```

The topside VM is the primary (default) VM, and will be the VM that is controlled when a machine name is not specified. To create and start the topside VM, you can run:

```
vagrant up
```

To [SSH](https://en.wikipedia.org/wiki/Secure_Shell#Usage) into the topside VM, you can run:

```
vagrant ssh
```

When you want to power off the topside VM, you can run:

```
vagrant halt
```

For more about the topside VM and why it is the primary VM, [see the Wiki][Vagrant wiki]. As for the other VMs, you can control them similarly by specifying the name of the machine you want to control in the command. For example:

```
vagrant up picamera1
```

```
vagrant ssh picamera1
```

```
vagrant halt picamera1
```

## Tips & tricks

### Networking

On the ROV, the Raspberry Pis will be connected to a [managed switch](https://en.wikipedia.org/wiki/Network_switch) to the topside to form a local network. This same networking setup can be modelled using Vagrant. Running `vagrant up` will statically assign the topside VM an IP address of `192.168.88.2` (where the IP address of the switch on the ROV will be `.1`) and install a DHCP server. As such, when running `vagrant up $name`, where `$name` is the name of another machine in the setup, the topside VM will assign it an IP address.

Particularly useful is the ability to bridge an adapter on the host machine to the Vagrant environment, allowing the Vagrant defined VMs to talk to physical hardware attached via the switch to the host machine. To do this, you will need to add the full name of the host machine's ethernet adapter to the `NETWORK_INTERFACES` array at the top of the `Vagrantfile`. You can get the full name of the interface by running:

```
VBoxManage list bridgedifs
```

If you are using Windows®, you will need to use the full path to the executable in Command Prompt. From [How to run `VBoxManage.exe`](http://serverfault.com/a/365435):

```
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list bridgedifs
```

See also: [Vagrant Networking](https://docs.vagrantup.com/v2/networking/index.html)

### SSH and Windows®

Windows® and SSH don't really get along. So, unfortunately, `vagrant ssh` doesn't *just work*. The good news is that there are [a lot](http://blog.osteel.me/posts/2015/01/25/how-to-use-vagrant-on-windows.html) [of ways](http://www.sitepoint.com/getting-started-vagrant-windows/) [to get it](https://ttmm.io/tech/vagrant-windows/) to work. [The easiest method is likely to use PuTTY.](http://stackoverflow.com/a/25394290/1267663)

### Squid proxy

A [Squid proxy server](http://www.squid-cache.org) is installed on the topside VM. This allows you to use the topside VM as a proxy for internet traffic from any machine on the same local network (i.e. `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16`). You can use this proxy by starting the topside VM:

```
vagrant up topside
```

And setting your `http_proxy` and `https_proxy` environment variables to `http://192.168.88.2/`:

```bash
export http_proxy=http://192.168.88.2:3128/
export https_proxy=http://192.168.88.2:3128/
```

Note that when running commands as root via `sudo`, you will need to pass the `-E` flag to keep your environment variables.

### IntelliJ IDEA

There exists a [Vagrant IntelliJ IDEA plugin](https://plugins.jetbrains.com/plugin/7379)