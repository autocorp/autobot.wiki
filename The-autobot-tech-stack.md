## The Stack

The key technologies the make up Autobot are: hubot, ansible, docker and drone.

The stack looks like this:

- Ansible (to configure the hosts)
- Docker, Docker-Machine, Docker-Compose (to maintain the containers)
- Virtual Machine & AWS (for compute power)
- Hubot with a Redis data store, deployed via drone
