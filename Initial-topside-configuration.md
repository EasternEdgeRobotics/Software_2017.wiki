This page details the initial steps required to bring the topside control module (TCM) onto the ROV network. This process is required **exactly once per installation** (that is, each time Ubuntu is installed on the TCM).

## Background

Most of the team's custom configuration of the TCM is described in its corresponding [[Ansible playbook|Ansible playbooks]], and can be applied idempotently via the `ansible-playbook` command (see [[Ansible playbooks]] for more information on the process). However, a fresh installation of Ubuntu needs to manually modified to allow remote access through which the playbook can be run.

## Prerequisites

From inside the project's source tree (see [[Vagrant environment]] for more information):

- `vagrant up captain`
- `vagrant ssh captain --command 'cd workspace && ansible-playbook playbooks/captain.yml'`

## Process

- (Optional) I like to take a moment to remove everything from the desktop and the default Unity launcher (the sidebar thingy; right-click and select "Unlock from Launcher")
- Set static IP address (`192.168.88.2`)
- Install an SSH server ([source](http://askubuntu.com/a/51926), summarized below)
    - `export http_proxy=http://192.168.88.3:3128/ && export https_proxy=http://192.168.88.3:3128/`
    - `sudo -E apt update`
    - `sudo -E apt install openssh-server`
    - `sudo ufw allow 22`
- The remaining configuration can be applied remotely via [[Ansible playbooks]].
