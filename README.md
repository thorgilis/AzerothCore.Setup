# AzerothCore Server Setup on Ubuntu

This guide walks you through setting up an **AzerothCore WotLK server on Ubuntu Linux**, installing **MySQL**, and adding the following modules:

- **mod-playerbots**
- **mod-ah-bot**
- **mod-solocraft**

It is written as a practical README you can keep alongside your server.

---

## 📋 1. System Requirements

- Ubuntu 20.04+ (22.04 recommended)
- 8+ GB RAM
- GCC / Clang toolchain
- MySQL 8.0+ or MariaDB 10.6+
- Git, CMake

---

## 🔧 2. Install System Dependencies

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install -y \
  git cmake make gcc g++ clang \
  libssl-dev libbz2-dev libreadline-dev \
  libncurses-dev libboost-all-dev \
  libmysqlclient-dev \
  unzip curl screen
```

---

## 📥 3. Clone AzerothCore

```bash
cd ~
git clone https://github.com/mod-playerbots/azerothcore-wotlk.git --branch=Playerbot
cd azerothcore-wotlk/modules
git clone https://github.com/mod-playerbots/mod-playerbots.git --branch=master
```

Initialize submodules:

```bash
git submodule update --init --recursive
```

---

## 📦 4. Add Modules

All modules live in:

```bash
azerothcore-wotlk/modules/
```

### 4.1 mod-playerbots

Already covered in the clone step above.

### 4.2 mod-ah-bot

```bash
cd ~/azerothcore-wotlk/modules
git clone https://github.com/azerothcore/mod-ah-bot.git
```

### 4.23 mod-solocraft

```bash
cd ~/azerothcore-wotlk/modules
git https://github.com/azerothcore/mod-solocraft.git
```

---

## 🏗️ 5. Build AzerothCore

```bash
cd ~/azerothcore-wotlk
./acore.sh install-deps
```

```bash
./acore.sh compiler all
```

```bash
./acore.sh client-data
```

---

## 💾 6. Populate SQL Info

Change the password to a more secure one.

```sql
DROP USER IF EXISTS 'acore'@'localhost';
DROP USER IF EXISTS 'acore'@'127.0.0.1';
CREATE USER 'acore'@'localhost' IDENTIFIED BY '<SECUREPASSWORD>';
CREATE USER 'acore'@'127.0.0.1' IDENTIFIED BY '<SECUREPASSWORD>';
GRANT ALL PRIVILEGES ON * . * TO 'acore'@'localhost' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON * . * TO 'acore'@'127.0.0.1' WITH GRANT OPTION;
FLUSH PRIVILEGES;
exit;
```

## 💾 6.1 Backup and Restore (For migration)
Backup all databases in to single file for restoration later.
```sh
mysqldump -u acore -p<SECUREPASSWORD> --databases acore_auth acore_characters acore_world acore_playerbots > ac_full_backup.sql
```

Restore the previously created file to a new server:
```sh
mysql -u acore -p<SECUREPASSWORD> < ac_full_backup.sql
```

---

## ⚙️ 7. Configure Server (REQUIRED before first run)

> ⚠️ **This step MUST be completed before starting the server, or it will not be able to connect to the Database.**

Edit the world.conf found at:

```bash
nano ~/azerothcore-wotlk/env/dist/etc/worldserver.conf
```

Find lines that look like the following and make sure they match the details you set in the SQL section above:

```ini
LoginDatabaseInfo     = "127.0.0.1;3306;acore;<SECUREPASSWORD>;acore_auth"
WorldDatabaseInfo     = "127.0.0.1;3306;acore;<SECUREPASSWORD>;acore_world"
CharacterDatabaseInfo = "127.0.0.1;3306;acore;<SECUREPASSWORD>;acore_characters"
```

Configuration files for modules are found in:

```bash
cd ~/azerothcore-wotlk/env/dist/etc/modules/
```

You can find the ones I use in the `confs` folder of this repo.

Copy them to the above folder on your server if you wish to use them as a template.

### 7.1 Update SQL

We need to update the SQL Database so we can connect to it:

```bash
mysql -u acore -p<SECUREPASSWORD> -e "UPDATE acore_auth.realmlist SET address = '<LAN IP>';"
```

---

## 🚀 8. First Run

> ⚠️ **IMPORTANT:** MySQL is running and Database credentials are correctly set in config files

During this step, AzerothCore will automatically:
- Create all core tables
- Import base world/auth/character SQL
- Apply all **module SQL** (Playerbots, Solocraft, and AHBot)

```bash
cd ~/azerothcore-wotlk
./acore.sh run-worldserver
```

- Wait for this process to finish (Ignore any mod-ah-bot errors for now).
- You will know when it's complete as you will end up on an `AC>` prompt.

### 8.1 Setup your GM Account

```bash
.account create YourAccount YourPassword
.account set gmlevel YourAccount 3 -1
```

### 8.2 Setup AH Mod

To do this, create an account:

```bash
.account create AuctionBot
```

Create a character:

```bash
.character create SellBuyBot AuctionBot 1 1 0 # Human Warrior
```

Use the below to get the account id and character id. **KEEP THESE FOR LATER:**

```bash
.pinfo SellBuyBot
```

Press `CTRL + C` to stop the server.

Open the mod-ah.conf:

```bash
nano ~/azerothcore-wotlk/env/dist/etc/modules/mod_ahbot.conf
```

Find the lines below, and edit the IDs to be the values from `.pinfo`:

```ini
AuctionHouseBot.Account = 62
AuctionHouseBot.GUID = 601
```

### 8.3 Test the Setup

```bash
screen -S world ./acore.sh run-worldserver
```

Wait until you see the `AC>` prompt, hopefully no errors popped up.

Then press `CTRL + A + D` to detach the screen, and run the below:

```bash
screen -S auth ./acore.sh run-authserver
```

Again should see no errors, and just hit `CTRL + A + D`.

Now try accessing the server! You should be good to go. If there are any issues, my best suggestion is to start digging through the logs.

---

## 🌐 9. Install phpMyAdmin (LAN Access Only) - **Entirely Optional**

phpMyAdmin allows you to manage your MySQL databases through a web interface from other devices on your local network.

### 9.1 Install phpMyAdmin and Apache (Optional)

```bash
sudo apt install -y phpmyadmin php-mbstring php-zip php-gd php-json php-curl apache2
```

During installation:
- Select **Apache2** as the web server
- Choose **Yes** when asked to configure the database with dbconfig-common
- Set a strong password for phpMyAdmin's database user (or use the same as your MySQL root password)

### 9.2 Enable Required PHP Extensions

```bash
sudo phpenmod mbstring
sudo systemctl restart apache2
```

### 9.3 Configure Apache for LAN Access

Edit the Apache configuration:

```bash
sudo nano /etc/apache2/conf-available/phpmyadmin.conf
```

Find the `<Directory>` section and modify it to allow LAN access. Look for lines like:

```apache
<Directory /usr/share/phpmyadmin>
    Options SymLinksIfOwnerMatch
    DirectoryIndex index.php
    # ... existing directives ...
</Directory>
```

Add or modify to include LAN access restrictions. Replace `192.168.1.0/24` with your actual LAN subnet:

```apache
<Directory /usr/share/phpmyadmin>
    Options SymLinksIfOwnerMatch
    DirectoryIndex index.php
    
    # Allow localhost and LAN access only
    Require ip 127.0.0.1
    Require ip 192.168.1.0/24
    Require ip ::1
</Directory>
```

**Note:** To find your LAN subnet, run:

```bash
ip addr show | grep "inet " | grep -v 127.0.0.1
```

### 9.4 Access phpMyAdmin

From a device on your LAN, open a web browser and navigate to:

```
http://YOUR_SERVER_IP/phpmyadmin
```

Replace `YOUR_SERVER_IP` with your server's LAN IP address (find it with `hostname -I`).

**Login credentials:**
- Username: `acore` (or `root` if you want full access)
- Password: The password you set for the MySQL user

---

## 📝 TODO

- Add some info about macros for summoning bots, and how that works.

---

## 🔧 Common Problems

- AH Bot may not actually have its DB tables created. If that is the case, you can find the SQL to run in the `modules/mod_ahbot/` folder.
- `tar -xvJf archive_name.tar.xz -C /path/to/destination/`
