The following table lists the servers that are available to us, their basic specs and people who manage them:

| name  | ip             | contact      | notes |
| ---   | ---            | ---          | ---   |
| prl1b | 10.200.14.121  | artem, julia | Julia subtyping project |  
| prl1d | 10.200.14.123  | oli          | RIR Development
| prl1e | 10.200.14.124  | peta         | JS analysis |
| prl2  | 10.200.14.52   | aviral       | R tracing |
| prl3  | 10.200.14.53   | aviral       | R tracing |
| prl4  | 10.200.14.54   | filip        | genthat, scala |
| prl5  | 10.200.14.25   | oli          | RIR development |
| ginger| 10.200.14.225  | guido        | RIR benchmarks |

All machines are on our private network and you can connect to them directly using the `faculty-vpn` as described [here](connecting-to-vpn).

# Public-ip gateway

If you can't get the VPN (you are not employed by the CTU), or if you need to share the access with someone from outside CTU, you can use the public-ip server `prl1.ele.fit.cvut.cz` and then forward your ssh connection. Say for instance you want to connect to `prl4`, then create the following section in your `~/.ssh/config` file:

    Host prl4
        Hostname 10.200.14.54
        User peta
        ProxyCommand ssh peta@prl1.ele.fit.cvut.cz nc %h %p

This of course requires that you have an account on both the final server you want to connect to, *and* on `prl1-ele-fit.cvut.cz`. To get account on the public ip server, send email with your desired username and your public key to peta. 

> The public-ip server is very limited, so please do not run or store anything on it.  

# Port forwarding

For each of the servers in our private network, ports `80` and `8000-9` are mapped to the public-ip server:

| server | port | public port |
| --- | --- | --- |
| prl1c | 80 | 8081 |
| prl2 | 80 | 8082 |
| prl3 | 80 | 8083 |
| prl4 | 80 | 8084 |
| prl5 | 80 | 8085 |
| prl1b | 8000-9 | 8100-8109 |
| prl1c | 8000-9 | 8110-8119 |
| prl2 | 8000-9 | 8120-8129 |
| prl3 | 8000-9 | 8130-8139 |
| prl4 | 8000-9 | 8140-8149 |
| prl5 | 8000-9 | 8150-8159 |

# Physical HW

| server | cores | RAM | local disk | array | notes |
| --- | --- | --- | --- | --- | --- |
| prl1 | 72 | 512 GB | 300 GB | 25TB | Hypervisor for the gateway and prl1d, prl1e |
| prl2 | 72 | 256 GB | 3.2TB + 4TB NVMe | 5TB | |
| prl3 | 72 | 256 GB | 2.2TB + 4TB NVMe | 5TB | |
| prl4 | 72 | 256 GB | 2.2TB + 4TB NVMe | 5TB | |
| prl5 | 48 | 256 GB | 4 TB NVMe + 7TB SSD + 3.6TB disk | 5TB | |

# Other Machines

We also have `violet.ele.fit.cvut.cz` which is normal desktop with 4TB disk and public ip inteded for us if we want to share data with the outside. 

# Troubleshooting

In general if you experience any issues, contact peta. Of course, if you just want ac account, contact the person responsible for the server you want to have access to. 

### Docker

If you want to run docker on prl2-5, let me know first since changes must be made to the os. 

### Process Limit

Process limit on `prl2`-`prl4` has been increased to 10000. 
