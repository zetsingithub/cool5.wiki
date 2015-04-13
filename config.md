### Intro
This module provides some useful functions to load/save/verify configuration from/to file. It also handle the command line arguments.

### Three levels of Configuration

This module load configuration from three places and combined them together to generate the final configuration internally.

1. base config file: including all the default values in it, distributed with Cool5 and shouldn't be modified unless you are the developer
2. user config file: user provide this file to override the values in base config file
3. command line arguments: all the value provided by this way have the highest priority, will override values both in base config file and user config file