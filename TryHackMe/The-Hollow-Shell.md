<img width="941" height="257" alt="image" src="https://github.com/user-attachments/assets/fb198da0-a0c9-433a-b4dc-e7ce98db7a8c" />##### We are given an IP address.

So first we run nmap -Pn on the given IP: 

<img width="1065" height="471" alt="Screenshot from 2026-08-16 16-44-01" src="https://github.com/user-attachments/assets/c9fc915e-e761-4420-949d-bb3175dbacbb" />


Then we know that there is an open port on 5000 and so we can try 
``` http:<IP>:5000```
That brings us to a login page website named lotus.
Firstly we inspect the HTML:
<img width="1440" height="739" alt="Screenshot from 2026-08-16 16-44-15" src="https://github.com/user-attachments/assets/46c557ec-c76b-40e9-8ac6-117026ee1858" />


We Found a developer seed: 
```
username: concriege
password: StayNoticed2024!
```
After we login we are pressented by a upload page. 

If we read the text that is written we can come up with a set of upload rules:
1) only json,gif,png... all that in a zip 
2) in the /hooks the code runs automaticly(VULN because then I can upload to there any code I want and it will run: code traveral)

#NOTE: 
Because we must upload a zip and every code file run on the /hook then we must do a "ZIP SLIP" method 

So lets build the zip that has the melicuis code!!!!


<img width="1101" height="319" alt="image" src="https://github.com/user-attachments/assets/79cb5d17-4ae6-4f81-912d-441e14c155d4" />

payload var:
<img width="941" height="257" alt="image" src="https://github.com/user-attachments/assets/46045d89-1f6c-4347-bd34-089655c60e90" />

Code explanation: 
The code takes file name and gives it a body.


We Are not done!:

After we run the code we use netcat to listen for the response;

the with my given code payload gives try-connect request to my own computer. 
So ALl that is left to do is to listen to that request and then accept it, and after that we will have access to the whole server. so then we can look intop the file and folder and find the flag!:

<img width="941" height="257" alt="image" src="https://github.com/user-attachments/assets/2c8d8ac9-c622-4a80-9053-b00d029e29c4" />














