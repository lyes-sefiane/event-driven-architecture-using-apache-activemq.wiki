# Objective
<p> The objective is to configure three VMs, named “mitsuke”, “ice-tea” and “covid” 😂 .</p>
<p> Each VM has a Docker engine 🐳 installed and are running on Hyper-V. </p>
<p> The swarm cluster is created with those three VMs, and the following table shows the role of each VM in the swarm cluster.</p>

Host Name| Status |
--- | --- |
mitsuke |  Manager  |
ice-tea | Worker-1 |
covid   | Worker-2 |


## VM Configuration

Settings | Description |
--- | --- |
Operating System |  Ubuntu 20.04.3 LTS  |
Architecture | x86_64 |
CPUs | 2 |
Total Memory | 1.878GiB |

## Docker Configuration

Settings | Description |
--- | --- |
Docker Engine |  version 20.10.8 |