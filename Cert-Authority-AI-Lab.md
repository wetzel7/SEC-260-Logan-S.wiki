
### Lab Synopsis

For this CA Lab, we will explore AI as we reviewed in class. Below, you are provided a prompt which when run, should provide you a good path. As with anything, take your time and read thoroughly to understand the overall workflow. You got this! - Lab source

#### Prompt

You are a Linux intern, and you have two Rocky 9.6 Linux VM servers. Your final objective is to create a Certificate Authority (CA) using OpenSSL. You will provide brief instructions and decode syntax commands and arguments encountered, as well as summarize any files created.

Host 1 = named "Web Server", it currently has httpd Apache running using a HTTP default URL

Host 2 = named "Certificate Authority", and it is a fresh install of Rocky with no services

First, create keys for both hosts. Afterwards, create Host 2 as a Certificate Authority. Next, you will request a digital certificate from the web server, securely transfer the certificate request from the web server to the CA, which then signs a corresponding digital certificate for the web server. Finally, you will securely copy the issued digital certificate to the web server's root user's home directory. This makes for a good save point, to double-check before proceeding any further. 

 

Sticky Note under Host 2 as hints = Make sure to use "Joyce310" as organization name, org unit name, and common name when prompted. When generating a private key for the web server and a certificate request, make sure the earlier entries match from the last sentence. Make sure to record the password set for the private key. No need for passphrases. Some common items to troubleshoot: syntax, file names, passwords, file paths, access, error messages, logs.

Final Output: Run individually "cat" commands to display the cacert.pem on CA, as well as the websrv.key and websrv.crt files on the web server.

Ok, that's everything. If you understand so far, then you may begin after providing a funny joke or saying involving cats.

https://chatgpt.com/share/68cdceb2-8794-8001-875a-c35c905b73c5


#### Step 1: Generate Keys for Both Hosts

1. On web server 1 (our first rocky box) run this command, openssl genrsa -aes256 -out /root/websrv.key 2048
> * openssl genrsa → generates an RSA private key
>
> * -aes256 → encrypts private key with AES-256 (will prompt for password)
>
> * -out /root/websrv.key → save as websrv.key in root’s home
> 
> * 2048 → key length in bits
>
> * File created: /root/websrv.key (private key, protected with password).

2. Create the file /root/ca.key using openssl genrsa -out /root/ca.key 4096 on rocky 2 box
> * 4096 → stronger RSA key length
>
> * No -aes256 → no passphrase here (simpler for lab use)
>
> * File created: /root/ca.key (CA private key, keep safe!).

#### Step 2: Turn Host 2 into a Certificate Authority

1. Create a self-signed root certificate using openssl req -x509 -new -nodes -key /root/ca.key -sha256 -days 3650 -out /root/cacert.pem
> * req → certificate request tool
>
> * -x509 → self-sign certificate instead of CSR
>
> * -new -nodes → skip encryption of key (no passphrase)
>
> * -key /root/ca.key → use the CA’s private key
>
> * -sha256 → hash algorithm
>
> * -days 3650 → valid for ~10 years
>
> * -out /root/cacert.pem → writes CA root certificate

> * Organization Name = Joyce310
>
> * Org Unit Name = Joyce310
>
> * Common Name = Joyce310
> * (other fields can be blank or default)
>
> File created: /root/cacert.pem (public CA certificate).
<img width="920" height="277" alt="{B054142C-27F7-41CF-AB08-7AD0478420BC}" src="https://github.com/user-attachments/assets/22021a62-2472-4070-b294-0acf21936533" />

#### Step 3: Create Certificate signing request on webserver

1. Using openssl req -new -key /root/websrv.key -out /root/websrv.csr
> * req -new → create a new certificate signing request (CSR)
>
> * -key /root/websrv.key → use the web server’s private key
>
> * -out /root/websrv.csr → save CSR file

Once again using 

> * Organization Name = Joyce310
>
> * Org Unit Name = Joyce310
>
> * Common Name = Joyce310
>
> File created: /root/websrv.csr (CSR for signing).

#### Step 4: Transfer CSR to CA

1. scp /root/websrv.csr Logan@10.0.17.63:/root/, allowing scp to secure copy over ssh to place csr file on ca host (web server command)

#### Step 5: Sign CSR on CA

1. openssl x509 -req -in /root/websrv.csr -CA /root/cacert.pem -CAkey /root/ca.key -CAcreateserial -out /root/websrv.crt -days 825 -sha256
> * x509 -req → issue certificate from CSR
>
> * -in websrv.csr → input CSR
>
> * -CA cacert.pem -CAkey ca.key → sign with CA’s cert + key
>
> * -CAcreateserial → makes cacert.srl to track serials
>
> * -out websrv.crt → issued certificate for web server
>
> * -days 825 → validity (~2 years, best practice)
>
> * -sha256 → signing hash
>
>
>
>Files created on CA:
>
> * /root/websrv.crt (signed server certificate)
>
> * /root/cacert.srl (serial number tracking file).

#### Step 6: Transfer Signed Certificate Back to Web Server

From CA: scp /root/websrv.crt Logan@10.0.17.36:/home/Logan/

On Web Server: sudo mv /home/Logan/websrv.crt /root/

#### Checking Files with Cat


*     cacert.pem

<img width="544" height="551" alt="{FBD54EC3-84B8-429B-BB97-CFDE6DE0CF2D}" src="https://github.com/user-attachments/assets/e130da84-3b41-4cf2-90ba-d876e81094fc" />


*     websrv.key

<img width="535" height="510" alt="{1E15D61E-E1DC-4016-85D8-16E18D379568}" src="https://github.com/user-attachments/assets/87735e53-aed4-48f9-8693-c26dc3b46372" />


*     websrv.crt 

<img width="558" height="449" alt="{69FCC3E2-0220-4E55-9591-D1E5A1E5A4C0}" src="https://github.com/user-attachments/assets/628f51a4-e236-4577-82b0-e3e6e4901fe2" />
