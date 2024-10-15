## Controller Support
Drivers and permissions are typically the cultrips for Xbox Controller related issues. Make sure you do the following things if you find yourself having issues.
- Ensure the root user is in the `input` group (linux)
```bash
sudo nano /etc/group
input:x:104:user1,user2,root
```
- Ensure you have the `evdev` python package insalled. This is included in `requirements.txt`, but double check.
```bash
sudo python3 -m pip install evdev
```
- Ensure you are running the application as root
```bash
sudo python3 app.py
```