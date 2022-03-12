# Port Fowarding  
With the exception of being directly connected to the broad internet instead of using NAT, you will have to port forward if you want to access EZchat from the broad internet.  
Luckily, port forwarding on modern-day routers is very simple. For a thorough tutorial on your router, check its Instructions or google it.

# Configuring Port Forwards  
EZchat only uses two ports: 80(http) and 443(https)  
These two external ports need to be forwarded to your host's IP  
  
Example config:  
![example port forward config](https://github.com/nevadex/ezchat/blob/dev/repo/port-forward-config.png?raw=true)