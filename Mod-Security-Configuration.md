## Mod Security is an open-source Web Application Firewall that integrates with Apache. It comes as a module which has to be compiled and installed. In order to provide protection to generic web applications, the Core Rules use the following techniques:

* HTTP Protection – detects violations of the HTTP protocol and a locally defined usage policy
* Real-time Blacklist Lookups – utilizes 3rd Party IP Reputation
* Web-based Malware Detection – identifies malicious web content by check against the Google Safe Browsing API.
* HTTP Denial of Service Protections – defends against HTTP Flooding and Slow HTTP DoS Attacks.
* Common Web Attacks Protection – detects common web application attacks
* Automation Detection – Detects bots, crawlers, scanners and other recognizable malicious activity
* Integration with AV Scanning for File Uploads – detects malicious files uploaded through the web application.
* Tracking Sensitive Data – Tracks Credit Card usage and blocks leakages.
* Trojan Protection – Detects access to Trojans horses.
* Identification of Application Defects – alerts on application misconfigurations.
* Error Detection and Hiding – Disguises error messages sent by the server.

### Pre-lab

1. Launch Apache Web VM
2. Create an index.html file in /var/www/html if one does not already exist (simply doing server# echo "Hello World" >/var/www/html/index.html will suffice)
3. To compare with later results, try the following simulated URLs attacks (read: not real) to your server from a browser and record what happens:

*     http://server-IP/?../../boot
*     http://server_ip??<script>XSS Attack</script>

<img width="759" height="322" alt="image" src="https://github.com/user-attachments/assets/ee297347-a9a1-4f68-8274-aecf58a9d8ce" />

<img width="934" height="281" alt="image" src="https://github.com/user-attachments/assets/aee81bc5-131f-47d7-b766-dbc6a3d57ecd" />

4. Rename /etc/httpd/conf.d/welcome.conf to something that does not end in "conf" so that Apache does not load it.
*     mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/backupwelcome

### Download and Install of ModSecurity

1. Installation
*     yum install mod_security -y
2. Check and confirm the integration of the module into apache  