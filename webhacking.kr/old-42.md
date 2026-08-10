# Given 

<img width="1696" height="521" alt="image" src="https://github.com/user-attachments/assets/c0c51e4a-a152-47c1-99ab-d7bbd61d279a" />

* First I check if there are intresting cookies, found nothing

#### Checking out the website - testing 
##### 1) dowlading the test.txt file, gave me some potential usernames 

<img width="617" height="521" alt="image" src="https://github.com/user-attachments/assets/10783eb4-c9db-4cdb-994b-2b37f696edcb" />


##### 2) Then I tried dowlading flag.docx => returned 'Access Denied' 

* Then I checked the page source

  <img width="1696" height="521" alt="image" src="https://github.com/user-attachments/assets/2b39c869-2e53-4fe1-a738-bb0c022421b3" />

* The important line is:
```html
<tr><td>1</td><td>read me</td><td>flag.docx [<a href=javascript:alert("Access%20Denied")>download</a>]</td></tr>
```
* coclusion: Access will forever be denied by clicking the download button


# Intuation - burp Suite

Opened burp suite and starting looking at the https traffic

found an intresting GET request after clicking download test.txt:

<img width="617" height="521" alt="image" src="https://github.com/user-attachments/assets/d0b87510-0e65-4ffa-9c73-615ecd239aa6" />


* What im looking for is how The Request is identifying the test.txt.
###### Ansert: 
```html
GET /challenge/web-20/?down=dGVzdC50eHQ= HTTP/1.1
```
in the line above I noticed that we give a perameter 'above', that means nothing, but the value of 'above' is what gave away the solution.

* down=dGVzdC50eHQ => i noticed that above is base64 code.
So I decoced it and got: test.txt
Meaning that if I can replace the above value with base64_encode(flag.docx) and then send the same GET request just with the new above value
Im supposed to the t flag.docx file

# SOLUTION 
1) Enable the proxy
2) change the 'above' value;

<img width="385" height="621" alt="image" src="https://github.com/user-attachments/assets/08356ac1-d162-49ff-b3b3-48a80c3a9832" />

<img width="787" height="494" alt="image" src="https://github.com/user-attachments/assets/8d24fca5-418e-4a17-aa39-ad26ba5bed94" />


* Then we get

<img width="787" height="494" alt="image" src="https://github.com/user-attachments/assets/2a8544c6-b860-4f0a-bc4b-85fdaaf52f96" />

Flag: FLAG{very_difficult_to_think_up_text_of_the_flag}
