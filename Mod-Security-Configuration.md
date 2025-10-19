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
     yum install mod_security -y
2. Check and confirm the integration of the module into apache
> Check for the configuration file generated with the default set of rules. The configuration file will be located inside the Apache custom modules folder "/etc/httpd/conf.d/mod_security.conf".
     

    [root@web conf.d]# pwd
    /etc/httpd/conf.d
    [root@web conf.d]# ll mod_security.conf
    -rw-r--r-- 1 root root 2139 Jun 10 2094 mod_security.conf

    [root@web conf.d]# httpd -M | grep security
    security2_module (shared)
> <img width="1284" height="261" alt="image" src="https://github.com/user-attachments/assets/be887b02-8b63-420e-b380-9104d7f2269e" />
3. Reviewing Configuration and Log Files - 
3. Restart Apache to verify the mod_security module is loaded on restart in apache logs
> <img width="1273" height="307" alt="image" src="https://github.com/user-attachments/assets/bf98fa6f-b854-4d54-a9ec-9cbb4bdd4060" />
     tail -n 15 /etc/httpd/logs/error_log

### Reviewing Configuration and Log Files 

The Mod_Security configuration file contains the include path for the rules which we can add for customization and also identify the log file path for further analysis.

Inspect  /etc/httpd/conf.d/mod_security.conf and look for the following and then verify that the activated_rules folder was created:
     # ModSecurity Core Rules Set configuration
     IncludeOptional modsecurity.d/*.conf
     IncludeOptional modsecurity.d/activated_rules/*.conf

### Core Ruleset Configuration

1. dnf -y install mod_security_crs
2. restart httpd service

### Core Ruleset Modification

A rule in the default set may cause issues in our lab environment so it needs to be disabled/commented out.

1. Navigate to /etc/httpd/modsecurity.d/activated_rules and vi modsecurity_crs_21_protocol_anomalies.conf
2. find the rule "Check that the host header is not an IP address"
3. Place a # before the line that starts
     

     SecRule REQUEST_HEADERS:Host "^[\d.:+$" 
     
     "phase:2,rev:'2',:ver...

4. Save file to disable rule
5. Restart Apache Server

Submisson
