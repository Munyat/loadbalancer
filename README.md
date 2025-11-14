# Apache Load Balancer Setup

This project shows how I set up a load balancer to distribute web traffic between two servers.

## 📸 What I Built

I created a system where one server (the load balancer) splits incoming website visitors between two other servers. This way if one server gets too busy or has problems, the other can handle the traffic.

## 🛠️ Steps I Followed

### 1. Getting Ready
First I made sure all my servers were running:
- 2 Web Servers (RHEL8)
- 1 Load Balancer (Ubuntu)
- 1 NFS Server (from previous project)
- 1 MySQL Database (from previous project)

![All Servers Running](screenshots/all_servers_running.png)

### 2. Fixing the Web Servers
I had to fix the log directories on my web servers so each one keeps its own logs:

```bash
# Stopped Apache, unmounted shared logs, made local logs
sudo systemctl stop httpd
sudo umount /var/log/httpd/
sudo mkdir -p /var/log/httpd/
sudo systemctl start httpd
```

![Log Fix](screenshots/umount_logs.png)
![Apache Working](screenshots/Web_Server_Apache_Status.png)

### 3. Setting Up the Load Balancer
On the Ubuntu server, I installed Apache and configured it as a load balancer:

```bash
sudo apt install apache2 -y
sudo a2enmod proxy proxy_balancer proxy_http
sudo systemctl restart apache2
```

Then I set up the configuration to split traffic between my two web servers.

![Load Balancer Config](screenshots/Configuration_File.png)

### 4. Testing Everything
I made sure the configuration was correct:
```bash
sudo apache2ctl configtest
# Output: Syntax OK ✅
```

![Config Test](screenshots/Configuration_Test.png)

I also tested that the load balancer could reach both web servers:
```bash
curl -I http://Web1
curl -I http://Web2
```

![Connectivity Test](screenshots/Connectivity_Test.png)

### 5. The Final Test
The most exciting part - watching the traffic get split between both servers! I refreshed the webpage multiple times and watched as requests showed up in both servers' logs.

![Traffic Distribution](screenshots/Access_Logs.png)

## 🎯 What I Learned

- How load balancers work in real life
- Configuring Apache for traffic distribution
- Troubleshooting server issues
- Monitoring traffic patterns through logs

## 🔗 Previous Work
This builds on my earlier project where I set up web servers with shared storage and a database.

**Check out my previous project:** [Web Infrastructure Setup](https://github.com/Munyat/DevOps_Tooling)