This page details the initial steps required to bring the topside control module (TCM) onto the ROV network. This process is required **exactly once per installation** (that is, each time Ubuntu is installed on the TCM).

## Background

Most of the team's custom configuration of the TCM is described in its corresponding [[Ansible playbook|Ansible playbooks]], and can be applied idempotently via the `ansible-playbook` command (see [[Ansible playbooks]] for more information on the process). However, a fresh installation of Ubuntu needs to manually modified to allow remote access through which the playbook can be run.

## Prerequisites

From inside the project's source tree (see [[Vagrant environment]] for more information):

- `vagrant up captain`
- `vagrant ssh captain --command 'cd workspace && ansible-playbook playbooks/captain.yml'`

## Process

- (Optional) I like to take a moment to remove everything from the desktop and the default Unity launcher (the sidebar thingy; right-click and select "Unlock from Launcher")
- Plug the Ethernet cable into the switch
- No really, plug the Ethernet cable into the switch
- Power on the switch
- Set static IP address (`192.168.88.2`):

    ![Step 1: Open System Settings](https://cloud.githubusercontent.com/assets/1623628/14154971/23720ba0-f69a-11e5-9a65-206d4bc576e9.png)
    ![Step 2: Open Network](https://cloud.githubusercontent.com/assets/1623628/14154972/2373169e-f69a-11e5-9235-f57d3d03669c.png)
    ![Step 3: Go to options for wired network](https://cloud.githubusercontent.com/assets/1623628/14154973/23735780-f69a-11e5-915d-52e0fb473d26.png)
    ![Step 4: Name the connection 'Rov'](https://cloud.githubusercontent.com/assets/1623628/14154975/23789ac4-f69a-11e5-915f-66842535842c.png)
    ![Step 5: Set the IP address](https://cloud.githubusercontent.com/assets/1623628/14154970/236d8c74-f69a-11e5-884a-c9867cacc22b.png)
    ![Step 6: Enable "Use this connection only for resources on its network" under options](https://cloud.githubusercontent.com/assets/1623628/14154969/2356ecbc-f69a-11e5-826c-cf45b6a3b68c.png)

- Install an SSH server ([source](http://askubuntu.com/a/51926), summarized below)
    - `export http_proxy=http://192.168.88.3:3128/ && export https_proxy=http://192.168.88.3:3128/`
    - `sudo -E apt update`
    - `sudo -E apt install openssh-server`
    - `sudo ufw allow 22`
- The remaining configuration can be applied remotely via [[Ansible playbooks]]