### How does it works on concept level

When you start an new Cool5 instance, it works likes below:

- load base config file
- parse command line arguments
- load user config file
- combine all the information above together to generate the final config
- create an new TCP socket and listen to accept client
- when new client arrival, peek an new connection from preconnection pool which connect to the back end socks5 proxy server
- forward all the data from client to back end socks5 server and  vice versa. (for UDP proxy, there are some extra works to do)

### Modules Overview

- cool5, top level component which combines all together
- config, load/save/check configuration
- line, logic unit for an proxy activity 
- tcpm, TCP mapping
- udpm, UDP mapping
- pool, preconnection pool
- log, log info to file in different level (debug/error/warning)
