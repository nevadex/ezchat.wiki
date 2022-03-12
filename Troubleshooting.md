# Troubleshooting your EZchat Installation

In the event that EZchat is having errors, check here and follow some basic troubleshooting tips to try and resolve the issue. If the issue still persists, make an Issue in the repository.

## Common Errors

**`Unhandled exception. System.Net.Sockets.SocketException (13): Permission denied`**
<br>Run the binary as a privileged user (sudo for linux, run as administrator for windows)


**`Unhandled exception. System.InvalidOperationException: Unable to configure HTTPS endpoint. No server certificate was specified, and the default developer certificate could not be found or is out of date.`**
<br>***You need the dotnet-sdk installed and it must be accessible from the command line to fix this.***
- Run `dotnet dev-certs https --clean`
- Run `dotnet dev-certs https -t`
- Run `dotnet dev-certs https --check`
- Identify the certificate is good with above command
- Run ezchat again

If the issue still persists, check out [this issue](https://github.com/dotnet/aspnetcore/issues/13565)

**`Unable to connect` errors when connecting from outside of local network**  
Configure [port forwarding](https://github.com/nevadex/ezchat/wiki/Port-Forwarding).  
If issue still persists, contact your router support or ISP.

## FS Errors
If errors that stem from file system operations occur, your best choice of action is to reset the file system.
<br>Run ezchat with flag `-resetfs` and with priviledge.
<br>EX. `sudo ./ezchatv2 -resetfs`
<br>This should fix issues, and restarting ezchat normally should work. If more errors arise, make an issue on the repository.

# If all else fails, make an issue.