# Objective
<p> The objective is to configure three VMs, named “Mitsuke” 😸, “IceTea” 🍹 and <a href="https://emoji.gg/emoji/2173_spray"><img src="https://emoji.gg/assets/emoji/2173_spray.png" width="30px" height="30px" alt="spray"></a> “Covid” 😂 .</p>
<p> Each VM has a Docker engine 🐳 installed and are running on Hyper-V. </p>
<p> The swarm cluster is created with those three VMs, and the following table shows the role of each VM in the swarm cluster.</p>

VM name | Role| Host Name | IP |
--- | --- | --- | --- |
Mitsuke |  Manager  | mitsuke |  192.168.1.4
IceTea | Worker-1 | ice-tea |  192.168.1.5
Covid   | Worker-2 | covid |  192.168.1.6


<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/hyper-v-manager.PNG" width="100%"/>
</p>

## Configuration

### VM

Settings | Description |
--- | --- |
Operating System |  Ubuntu 20.04.3 LTS  |
Architecture | x86_64 |
CPUs | 2 |
Total Memory | 1.878GiB |

### Docker

* [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

Settings | Description |
--- | --- |
Docker Engine |  version 20.10.8 |

```
TODO : add docker info 
```


# Manager Node & Swarm Cluster Initialization

```
docker swarm init --advertise-addr <manager node IP address>
```