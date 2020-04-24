> This is now mostly outdated, please refer to the [server configuration](https://github.com/PRL-PRG/server-config) repository instead.

The following table lists the servers that are available to us, their basic specs and people who manage them:

| name  | ip             | contact      | notes |
| ---   | ---            | ---          | ---   |
| prl1e | 10.200.14.124  | peta         | JS analysis |
| prl2  | 10.200.14.52   | aviral       | R tracing |
| prl3  | 10.200.14.53   | aviral       | R tracing |
| prl4  | 10.200.14.54   | filip        | genthat, scala |
| prl5  | 10.200.14.25   | oli          | RIR development |

All machines are on our private network and you can connect to them directly using the `faculty-vpn` as described [here](connecting-to-vpn).

# Public-ip gateway

See the [server configuration](https://github.com/PRL-PRG/server-config) for gateway information for access without VPN (non-CTU employees & students).

# Port forwarding

> Port forwarding will be disabled shortly. Servers will have their port 80 opened (see the configuration repo for more details).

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

# Troubleshooting

In general if you experience any issues, contact peta. Of course, if you just want ac account, contact the person responsible for the server you want to have access to. 

### Docker

If you want to run docker on prl2-5, let me know first since changes must be made to the os. 

### Process Limit

Process limit on `prl2`-`prl4` has been increased to 10000. 
