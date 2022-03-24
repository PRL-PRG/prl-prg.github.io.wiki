The following table lists the servers that are available to us, their basic specs and people who manage them:

| name  | contact      | purpose         | cores | RAM | local disk | array |
| ---   | ---          | ---             |  ---  | --- | ---        |   --- |
| prl1  | peta         | hypervisor, gateway |    72 | 512 GB | 300 GB | 25TB | 
| prl1e | peta         | JS analysis     |       |        |        |      |
| prl2  | aviral       | R tracing       |    72 | 256 GB | 3.2TB + 4TB NVMe | 5TB |
| prl3  | aviral       | R tracing       |    72 | 256 GB | 2.2TB + 4TB NVMe | 5TB |
| prl4  | filip        | genthat, scala  |    72 | 256 GB | 2.2TB + 4TB NVMe | 5TB |
| prl5  | oli          | RIR development |    48 | 256 GB | 4 TB NVMe + 7TB SSD + 3.6TB disk | 5TB |

All machines are on our private network and you can connect to them directly using the `fit-vpn` as described [here](connecting-to-vpn). For info on how to connect and log in to the servers, please refer to the [server configuration](https://github.com/PRL-PRG/server-config) repository instead.

# Troubleshooting

In general if you experience any issues, contact peta. Of course, if you just want ac account, contact the person responsible for the server you want to have access to. 

### Docker

If you want to run docker on prl2-5, let me know first since changes must be made to the os. 

### Process Limit

Process limit on `prl2`-`prl4` has been increased to 10000. 
