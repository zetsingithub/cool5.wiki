### How does it works on concept level

When you start an new Cool5 instance, it works likes below:

1. load base config file
2. parse command line arguments
3. load user config file
4. combine all the information above together to generate the final config
5. create an new TCP socket and listen to accept client
6. when new client arrival, peek an new connection from preconnection pool which connect to the back end socks5 proxy server
7. forward all the data from client to back end socks5 server and  vice versa. (for UDP proxy, there are some extra works to do)

### Modules Overview

- cool5, top level component which combines all together
- config, load/save/check configuration
- line, logic unit for an proxy activity 
- tcpm, TCP mapping
- udpm, UDP mapping
- pool, preconnection pool
- log, log info to file in different level (debug/error/warning)
