# The Ultimate Guide to Setting Up ezXSS on Oracle Cloud Free Tier ARM Server

- **Source URL:** https://medium.com/@curiouskhanna/the-ultimate-guide-to-setting-up-ezxss-on-oracle-cloud-free-tier-arm-server-a60677b2ac2a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250318214737/https://medium.com/@curiouskhanna/the-ultimate-guide-to-setting-up-ezxss-on-oracle-cloud-free-tier-arm-server-a60677b2ac2a?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9100 (id 9100)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Ultimate Guide to Setting Up ezXSS on Oracle Cloud Free Tier ARM Server

Who said security tools have to be boring? Let’s turn your Oracle Cloud ARM server into an XSS-catching machine with Docker, and have some fun along the way!

## Getting Your Cloud Server Ready

First, let’s grab ourselves a shiny new ARM server from Oracle’s free tier offerings:

1\. Sign up for Oracle Cloud Free Tier (it’s actually free )

2. Head to Compute > Instances and click “Create Instance”

3. Pick an ARM-based shape (VM.Standard.A1.Flex) — flex those ARM muscles! 💪

4. Choose Ubuntu as your OS (it’s like Linux with a friendly smile)

5. Set up your SSH keys and networking

6. Launch your instance and do a little victory dance

## Making Contact with Your New Digital Friend

SSH into your server (fancy tech talk for “let’s talk to our new server”):

`ssh -i ~/path/to/your/key username@your_server_ip`
If your terminal suddenly fills with text, don’t panic! That’s just your server saying “hello”!

## Installing Docker: Container Magic

Let’s get Docker installed — it’s like having magical shipping containers for your software:

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=arm64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
sudo usermod -aG docker $USER
```
Log out and back in — your server needs a quick nap to process its new Docker powers

## Setting Up Our Docker Playground

Let’s create a network where all our containers can play nicely together:

Portainer: Your Docker’s Personal Assistant

```
mkdir -p ~/docker/portainer
cd ~/docker/portainer
cat > docker-compose.yml << 'EOF'
version: '3'
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/data
    ports:
      - "9000:9000"
    networks:
      - ezxss_network
networks:
  ezxss_network:
    external: true
EOF
docker-compose up -d
```
Portainer is like having a butler for your Docker containers — “Jenkins, please restart the database, it’s being moody again.”

## Nginx Proxy Manager: The Traffic Director

```
mkdir -p ~/docker/npm
cd ~/docker/npm
cat > docker-compose.yml << 'EOF'
version: '3'
services:
  npm:
    image: 'jc21/nginx-proxy-manager:latest'
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
      - '81:81'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    networks:
      - ezxss_network
networks:
  ezxss_network:
    external: true
EOF
docker-compose up -d
```
Nginx Proxy Manager is like that organized friend who always knows where everything should go — “HTTP traffic? Right this way, sir!”

**ezXSS: The Star of Our Show**

```
mkdir -p ~/docker/ezxss
cd ~/docker/ezxss
cat > docker-compose.yml << 'EOF'
version: '3'
services:
  ezxss:
    image: thenerdlabs/ezxss:latest
    container_name: ezxss
    restart: unless-stopped
    expose:
      - "80"
    volumes:
      - ./ezxss-data:/var/www/html/ezXSS
    environment:
      - MYSQL_HOST=db
      - MYSQL_DATABASE=ezxss
      - MYSQL_USER=ezxss
      - MYSQL_PASSWORD=SuperSecurePassword123!
    depends_on:
      - db
    networks:
      - ezxss_network
  db:
    image: mariadb:10.5
    container_name: ezxss-db
    restart: unless-stopped
    volumes:
      - ./db-data:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=EvenMoreSecureRootPassword456!
      - MYSQL_DATABASE=ezxss
      - MYSQL_USER=ezxss
      - MYSQL_PASSWORD=SuperSecurePassword123!
    networks:
      - ezxss_network
networks:
  ezxss_network:
    external: true
EOF
docker-compose up -d
```
Your database and ezXSS are now roommates — hopefully they don’t fight over who left dishes in the sink!

## Opening the Doors: Firewall Configuration

Time to tell Oracle Cloud’s firewall to let visitors in:

1\. Navigate to your Oracle Cloud dashboard (grab a coffee, this might take a while)

2. Find Networking > Virtual Cloud Networks

3. Click on your VCN, then your subnet

4. Edit the Security List to add Ingress Rules for:

— Port 80 (HTTP): For regular web traffic

— Port 443 (HTTPS): For encrypted web traffic

— Port 81: For Nginx Proxy Manager’s admin panel

— Port 9000: For Portainer’s web interface

Your server can now talk to the outside world! It’s like giving your digital pet a phone.

## ## Setting Up Your New Toys

### Portainer Setup

1\. Visit [http://your\_server\_ip:9000](https://web.archive.org/web/20250318214737/http://your_server_ip:9000/)

2. Create an admin user (please don’t use “admin123” — your server deserves better)

3. Choose the “Local” environment

4. Enjoy your beautiful container dashboard!

Look at all those containers! You’re basically running a mini data center now.

## Nginx Proxy Manager Setup

1\. Visit [http://your\_server\_ip:81](https://web.archive.org/web/20250318214737/http://your_server_ip:81/)

2. Log in with:

— Email: [admin@example.com](https://web.archive.org/web/20250318214737/mailto:admin@example.com)

— Password: changeme

3. Change these credentials immediately (unless you want random internet strangers as admins)

4. Add a proxy host for ezXSS:

— Domain: your\_domain.com (or use your IP address)

— Scheme: http

— Forward Hostname: ezxss

— Forward Port: 80

— Enable “Block Common Exploits”

— If you have a domain, add SSL with Let’s Encrypt (free security padlock!)

Your Nginx Proxy Manager is now directing traffic like a pro! It’s the air traffic controller of your server.

## ezXSS Final Setup

1\. Visit your domain or IP address in a browser

2. Follow the ezXSS setup wizard:

— Enter database details from your docker-compose file

— Create an admin account

— Configure your settings

Congratulations! Your XSS hunting platform is ready to catch those pesky cross-site scripting vulnerabilities!

## Extra Security (Because We’re Paranoid)

Add some local firewall rules for good measure:

```
sudo apt install -y ufw
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 81/tcp
sudo ufw allow 9000/tcp
sudo ufw enable
```
It’s like having both a moat AND a drawbridge for your digital castle.

## You Did It!

You’ve successfully set up ezXSS with Nginx Proxy Manager and Portainer on an Oracle Cloud Free Tier ARM server! Your very own XSS hunting platform is up and running, and you didn’t spend a dime.

Remember to use your new powers responsibly — only test for XSS on websites you have permission to test!

If your server starts sending you birthday cards, that’s not normal. Seek technical support immediately.

Happy hunting! 🕵️♂️🐳
