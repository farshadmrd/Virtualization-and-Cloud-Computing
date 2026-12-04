# Docker Swarm HA Stack with Ansible

An Ansible playbook that provisions a small high-availability Docker Swarm cluster on Vagrant VMs and deploys a self-hosted stack on top of it:

- **Forgejo** (Git hosting), **Authelia** (SSO / OIDC) and **Grafana** (monitoring), all running as replicated services
- **Traefik** as reverse proxy with HTTPS, behind a **Keepalived** virtual IP
- **PostgreSQL** and **Redis** as backing services, **NFS** for shared storage
- **Prometheus**, **Alloy** and provisioned Grafana dashboards for metrics and logs
- A local Docker registry for the custom images, and Ansible Vault for secrets

## Usage

The **Vagrantfile** contains several configuration variables that should be adjusted according to your environment.  
In particular, you may need to modify:

- **`provider`** — the virtualization backend you want to use (`virtualbox`, `vmware_desktop`, `libvirt`)

- **`KEY_FILE_PATH`** — the path to your own public SSH key, which will be uploaded to all VMs

- **`RAM_SIZE`**, **`CPU_COUNT`**, **`CONTROL_RAM_SIZE`**, **`CONTROL_CPU_COUNT`** — the amount of RAM and CPU to allocate to the control node and the worker nodes, based on the resources available on your host machine.

From *your host machine* you can use:

- `vagrant up` to start the virtual machines  

- `vagrant destroy -f` to remove them  

- `vagrant ssh control` to access the control node  

- `vagrant ssh node1` to access the first worker node  

- `vagrant ssh node2` to access the second worker node  

We recommend creating a snapshot after the initial setup, for example: `vagrant snapshot create <node> clean`.
This allows you to quickly restore a *clean* state at any time using `vagrant snapshot restore <node> clean` avoiding the need to re-orchestrate the entire environment from scratch.

*Inside the control node*, the playbook is available in the `/vagrant` directory.  
From there, you can use the `make` command to perform the following operations:

- `python-setup`: initialize the Ansible environment on the control node.  
  **Run this as the very first step after bootstrapping the control node.**

- `ping`: verify that Ansible can reach all nodes

- `setup-all` (default): execute the full Ansible playbook.  
  **This target runs when you simply execute `make` with no arguments.**

- `registry`: install only the local Docker registry

- `images`: rebuild Docker images and push them to the local registry

- `deploy`: rebuild Docker images and deploy the complete stack

- `services`: deploy only the stack (without rebuilding images)

- `update`: update configuration files and apply stack changes  
  *(use `docker service update --force vcc_[servicename]` to manually restart a single service)*

After the orchestration completes, two Docker Swarm stacks are deployed automatically:

- **`registry`** — provides the shared local Docker registry used by all nodes  
- **`vcc`** — runs the full application stack.

## DNS names

**Remember: to access the project websites from your local browser, you must add host aliases on your host machine, pointing to the Virtual IP address `192.168.255.100`.**
