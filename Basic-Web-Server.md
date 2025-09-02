## TASK 1

### Installing a Simple Rocky OS Web Server 

### Basic Steps (Pre Config, Fresh OS):

1. Snapshot

2. Create local user account using sudo useradd -m username && sudo passwd username

3. Add new user to wheel group (rocky's admin group) sudo usermod -aG wheel username

4. Change default account passwords, sudo passwd (default/root username)

5. Change system hostname, sudo hostnamectl set-hostname NewHostNameIdentifier

5. type "exit" to close login session and log back in to see new changes

***

### HTTPD/Apache Set-up

1. Via CLI run ip addr and take note of the IPv4, also making sure there is a non-loopback address

2. Check connection and valididate 0% packet loss with ping -c1 google.com

3. Provided successful connection, install apache/httpd with dnf install -y httpd

4. Enable the HTTP Daemon to start on boot, start the apache serice, and check the status using sudo systemsctl enable httpd && sudo systemctl start httpd && sudo systemsctl status httpd | grep -i "active"

5. Allow HTTP through the firewall (LIKE YOU DIDN'T THE LAST TIME) using sudo firewall-cmd --permanent --add-port=80/tcp

6. Reload firewall config and verify the firewall is open using sudo firewall-cmd --reload && sudo firewall-cmd --query-port=80/tcp (should warrant a "yes")(if an error is encountered check apache error logs using sudo journalctl -u httpd)

***

### Testing the Server

1. Curl the web server, curl -s http://Your_IP_Here | grep -i "powered by rocky linux"

2. run Sudo dnf install -y dnf-plugins-core && sudo dnf install -y epel-release && sudo dnf config-manager --set-enabled crb && sudo dnf update -y && dnf install -y lynx

3. launch lynx web browser using your ipv4 address, lynx http://Your_IP_Here

