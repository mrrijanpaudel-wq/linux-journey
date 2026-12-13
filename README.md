🐧 I've been learning Linux. Here are my organized notes, from the basics to servers.

Nothing fancy, just what I practiced hands-on. 👇

━━━━━━━━━━━━━━━━━━
📁 1. NAVIGATION & FILES
━━━━━━━━━━━━━━━━━━
• pwd → show current directory
• ls / ls -lah → list files (with details + hidden)
• cd → change directory (cd .. = go back, cd ~ = home)
• mkdir -p a/b/c → create nested folders
• touch → create an empty file
• cp / mv / rm → copy / move or rename / delete
• cat, cat -n → view small files (with line numbers)
• less → view large files
• vim → i = insert, Esc, then :wq = save & quit
• history → past commands

👤 2. USERS & GROUPS
• whoami → current user
• sudo adduser → create a user
• su - user → switch user
• sudo usermod -aG sudo user1 → give sudo access
• sudo groupadd devs → create a group
• sudo passwd user1 → set a password

📦 3. PACKAGE MANAGEMENT (apt)
• apt update → refresh the package list
• apt upgrade → upgrade installed software
• apt install / remove → add or remove a package
• apt purge → remove the package + its config files
• apt show → package details
• apt list --installed → what's installed

🔐 4. PERMISSIONS
• drwxr-xr-x = type | owner | group | others
• r=4, w=2, x=1 → chmod 755 = rwx r-x r-x
• chmod u+x file / chmod a-w file
• chown user file → change owner
• chgrp group file → change group

⚙️ 5. PROCESSES
• ps aux → all running processes
• ps aux | grep nginx → filter by name
• top / htop → live process monitor
• python3 main.py & → run in background
• kill PID → stop a process
• kill -9 PID → force stop
• pkill python → kill by name

🛠️ 6. SERVICES (systemctl)
• systemctl status | start | stop | restart <service>
• reload → apply config without stopping
• enable → start automatically at boot

🌱 7. ENVIRONMENT VARIABLES & PATH
• name="Rijan" → shell variable
• export name → pass it to child processes
• printenv / env → list environment variables
• echo $PATH → where Bash looks for commands
• export PATH="$PATH:$HOME/my-programs" → extend PATH
• which / type / command -v → locate a command

🐚 8. BASH CONFIG & ALIASES
• ~/.bashrc → interactive shell config
• source ~/.bashrc → apply changes instantly
• alias ll='ls -lah' → create shortcuts
• unalias ll → remove an alias
• PS1 → customize the prompt

🔣 9. SYMBOLS TO REMEMBER
• $ → variable value
• ~ → home directory
• . / .. → current / parent directory
• > → overwrite output to a file
• >> → append output to a file
• | → pipe output into another command

🗜️ 10. ARCHIVING & COMPRESSION
• tar -cf a.tar folder/ → archive
• tar -tf a.tar → list contents
• gzip / gunzip → compress / decompress
• zip → archive + compress in one step

⏰ 11. CRON (SCHEDULING)
• crontab -l → list scheduled jobs
• crontab -e → edit jobs
• crontab.guru → decode cron schedules

🗂️ 12. FILESYSTEM LAYOUT
• / → root
• /home → user files
• /etc → system config
• /var → logs & changing data
• /usr → software, commands, libraries
• /tmp → temporary files

🌐 13. SERVERS (just getting started)
• NGINX → web server, can host multiple websites
• systemctl status nginx → check if it's running
• FileZilla → move files between my system and a server

━━━━━━━━━━━━━━━━━━
💡 My 4 key takeaways:
→ export shares variables with child processes
→ PATH tells Bash where to find commands
→ .bashrc stores your shell setup
→ source applies changes without restarting

Next up: NGINX, deployment, and shell scripting. 🚀

What Linux command saved you the most time? Tell me below 👇

#Linux #LearningInPublic #DevOps #SystemAdministration #Ubuntu #OpenSource #Terminal #BeginnerToPro
