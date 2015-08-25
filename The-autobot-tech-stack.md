## The Stack

The key technologies the make up Autobot are: hubot, ansible, docker and drone.

The stack looks like this:

- Ansible (to configure the hosts)
- Docker, Docker-Machine, Docker-Compose (to maintain the containers)
- Virtual Machine & AWS (for compute power)
- Hubot with a Redis data store, deployed via drone

![autobot tech stack](https://github.com/autocorp/autobot/blob/master/docs/autobot-technologies.png)

In the diagram above you can see a local machine is used to host all the required software. The local machine also hosts the development environment (contained inside VirtualBox). The Production environment is hosted on AWS, and managed via Ansible on the local machine.
