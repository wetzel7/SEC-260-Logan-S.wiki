## Use Wireshark on Kali for HTTP packet capture 

### Steps - GET

1. Open up Wireshark to get ready to capture packets

2. Start the capture

3. Go to the website on 192.168.4.243/forms and find the link to the GET.html Form

4. Click on the GET form - fill it out and submit

5. Stop the capture

6. Review the capture and answer the following:

* Can you find the Form in the HTML from the server? Post Screenshot of the Form with highlighted packet details

<img width="1074" height="526" alt="{32DFD18E-D243-453D-8587-BB9D3D215AA1}" src="https://github.com/user-attachments/assets/c87c778f-75b4-4ed5-ad9c-299f828d9ddd" />

* Can you find the GET Request that is created when you submit the form? Post Screenshot with highlighted packet details

<img width="1213" height="19" alt="{BF2EACF0-FE1A-4089-BE77-AAE4EAF7951E}" src="https://github.com/user-attachments/assets/ec799344-bcaa-4123-8cd4-ac5d73b7f9df" />


* Where can you find the submitted values in the packet that was sent to the server? Post Screenshot with highlighted packet details
> * You can find the submitted values in the GET /forms/.get.php?first-name=Logan&favorite-color=Blue, under the HTTP encapsulation URI requests parameters
<img width="1079" height="254" alt="{CF648D8A-A1C2-4191-B3E6-2E32A053DC6B}" src="https://github.com/user-attachments/assets/043c6cbc-0f01-45af-8e48-16149b670995" />

#### STEPS - POST:

Repeat steps 2 -5 but this time use the POST.html file 
> * 2. Start the capture

> * 3. Go to the website on 192.168.4.243/forms and find the link to the GET.html Form

> * 4. Click on the GET form - fill it out and submit

> * 5. Stop the capture

* Can you find the Form in the HTML from the server? Post Screenshot of the Form with highlighted packet details

<img width="1177" height="550" alt="{D90E16E1-6EE8-450E-B9EB-6FE5B3894D48}" src="https://github.com/user-attachments/assets/eff94ddf-7acf-4d2b-803a-1ef640906386" />


* Do you see the "method" that is used by the form? Post Screenshot with highlighted packet details

<img width="811" height="254" alt="{CC38689D-72E4-4848-82A2-91988A26A180}" src="https://github.com/user-attachments/assets/05e02971-2f5a-44cd-b7b0-5de6035723f6" />


* Can you find the POST Request that is created when you submit the form? Post Screenshot with highlighted packet details

<img width="872" height="449" alt="{E2CA11E0-1B17-4459-848D-CC43E1FDD383}" src="https://github.com/user-attachments/assets/e84d2d06-4063-422b-b9b9-3781ca3e0e6a" />

* What is the big difference from the GET file in the packet that was sent to the server? Explain & Post Screenshots to backup explanation
> * The big difference is the difference in how the two methods handle the information input into them, the GET method sends the data in the URL with a query string, POST encodes the data in a format and sends it via the message body

 