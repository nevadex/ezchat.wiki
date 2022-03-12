# Todo for EZchat
Please check here before posting a suggestion.
Full changelog on the respective release page.

### v2.9:
- [ ] Better message gui
- [ ] Pinging/tagging
- [ ] Direct messaging
- [ ] Deleting/editing messages
- [ ] OTP authentication
- [ ] Improve old code (msglog,banlist,etc)

### v2.8:
- [x] style gui
- [x] Dark/light mode
- [x] File transfer
- [x] CLI arguments
- [x] Render links and images

### v2.7:
- [x] Fix profanity filter
- [x] Admin revamp
- [x] Automatic updating checking

### 2.6 (rev 6):
- [x] Config file
- [x] MOTD
- [x] Fix ports
- [x] Secure admin
- [x] Prepare repo
- [x] Prepare app for release

# Full Changelog

### v2.8:  
new features:  
loading screen with refresh button
styled GUI with Bootstrap  
new settings menu  
settings save in browser with LocalStorage  
dark mode  
command line arguments  
render links  
render images and videos  
full upload/download file system  
client list italicizes you instead of showing "(you!)"  
new configuration options: userCharLimit messageChatLimit filesystem filterFileExts allowedFileExts blockedFileExts autoDisplayImages fsDirectoryfileSizeLimit maxFiles secureFileNames  
new admin controls: resetFS  

bug fixes:  
diversified files  
minified wwwroot files  
fixed filter/uid modes  
does not require priv anymore  
server side msg validation  
console output gives more information

### v2.7:
new features:  
improved security within Admin controls
new admin controls: Clear Cache, Reload Config, Refresh All Clients, Change Motd, Pause Chat, Stop Chat  
added config option for recent message  
overhauled filter  
automatic update checking  

bug fixes:  
Banning a user will take effect after refresh  
Username changes won't update on client list  
Admin privilege could be spoofed via dev tools  

### v2.6 (rev 6):
new features:
config file with TOML  
message of the day  
listening ports work properly  
admin is secure  

### v2.5 (rev 5):  
new features:  
online user list  
admin panel  

### v2.4 (rev 4):  
new features:  
updated profanity filter  
show uids mode  
changed gui  
connection status >  
	reconnect feature  
	connection status updates frequently  
backend updates >  
	added uids  
	logs show uids  
	uids are stored with recent messages  

### v2.3 (rev 3):  
new features:  
recent message log  
tts mode  
profanity filter  
message clear  
username and message char limit (20 and 200)  
no space in username  
press enter to send message  
escape button  