### Common Attack Type Protection

Now your web server is ready to protect against common attack types like XSS, SQL Injection, Protocol Violation, etc. as we have installed Core Rule and turned on Rule Engine. 

#### XSS Attack: 

1.  Open a browser and request a "simulated" bad page from your server with the <script> tag at the end of URL. Such as:

```
     http://192.168.1.20/??<script>XSS_Attack</script>
```

<img width="788" height="352" alt="{B70C025F-D04F-4564-9CA9-52439A56EDA8}" src="https://github.com/user-attachments/assets/43679545-455c-4eba-a26d-61ffc6f59585" />

Monitoring the modsec_audit.log in the /var/log/httpd folder:

<img width="1284" height="871" alt="{E21A23F6-7980-4B97-AC2B-D8E7E5E02F2C}" src="https://github.com/user-attachments/assets/661d0ebf-9f25-4f81-a6a9-0d6ada0f77fe" />


#### Directory Traversal Attack:
#### Telnet Web Client