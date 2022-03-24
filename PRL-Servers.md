The following table lists the servers that are available to us, their basic specs and people who manage them:

| name  | contact      | notes |
| ---   | ---          | ---   |
| prl1e | peta         | JS analysis |
| prl2  | aviral       | R tracing |
| prl3  | aviral       | R tracing |
| prl4  | filip        | genthat, scala |
| prl5  | oli          | RIR development |

For info on how to connect and log in to the servers, please refer to the [server configuration](https://github.com/PRL-PRG/server-config) repository instead.

All machines are on our private network and you can connect to them directly using the `fit-vpn` as described [here](connecting-to-vpn).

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
