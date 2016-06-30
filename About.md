`lifx_dash` is a simple command-line tool to monitor your network for [Amazon Dash button](https://www.amazon.com/Dash-Buttons/b?ie=UTF8&node=10667898011) presses and toggle [LIFX](http://www.lifx.com) lights ON and OFF. The tool provides two commands, `monitor` and `snoop`.                                
                                                                             
Use `snoop` to listen for Dash presses on your network, and identify the button's MAC address.                                                        
                                                                             
Use `monitor` (with a MAC address and LIFX HTTP API token) to respond to presses, and toggle your lights ON and OFF. You can optionally pass a bulb selector, or choose to daemonize the `monitor` process.                      
                                                                             
A `config` command also exists, allowing you to set default options for `monitor` and `snoop`.                                                       