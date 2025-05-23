# Installation Guide
## Prerequisites
* QBittorrent
* Python >=3.10
* Sanity (Not Required)
## QBittorrent Setup
Sail Client requires QBittorrent to download torrents and to connect to QBittorrent properly, we use the built-in server for QBittorrent. But it is not enabled automatically, you need to manually enable it in settings
1. Go to settings 
* ![image](https://github.com/user-attachments/assets/236df818-30c3-4d08-8187-87b996c92d85)
2. Click WebUI
* ![image](https://github.com/user-attachments/assets/c1d5d22e-3d30-49b4-9ecf-ea3e5539ec6d)
3. Enable Web User Interface (Remote control)
4. Set a username and password, then run `setup.py`
> Reminder: the password will be stored in plain text, so don't set it to something similar to the password you would use on a website
## Setup.py
When you run setup, you are going to see a prompt warning you about enabling the server, ignore it as you followed [QBittorrent Setup](https://github.com/lietzen-proto/Sail-Client/wiki/_new#qbittorrent-setup)
* It will then ask for the username you set earlier
>![image](https://github.com/user-attachments/assets/cedf21e5-e4ef-4298-831b-8b9d258e5ea5)
* follow setup to completion, then launch Sail Client from your preferred app launcher.