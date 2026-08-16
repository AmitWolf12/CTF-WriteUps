# BitHug

First we are given:
<img width="1325" height="131" alt="image" src="https://github.com/user-attachments/assets/df84cc96-f691-40aa-8629-c6d034bdc45f" />




## Step 1 - explore the actual app
<img width="722" height="516" alt="image" src="https://github.com/user-attachments/assets/61125369-da80-49a5-ab13-68d2b0c8f2ca" />

whenever you see a login page like this one^^^^^ we need to try sql injection (maybe even explore with sqlmap)
<img width="722" height="516" alt="image" src="https://github.com/user-attachments/assets/6c6ec792-0e04-416b-b63b-f773b1daf2f2" />

error: Bad username or password


after Creating my own repo I got to: 
<img width="813" height="919" alt="image" src="https://github.com/user-attachments/assets/2966f09d-06e6-4aa4-b003-290345c435f1" />

I can see two things: 
* we have a repo link, so maybe we can get into others without authentication ```http://Amit@wily-courier.picoctf.net:64340/Amit/amit.git```
* we can create a webhook (still dont know what it means, so we will find out our selfs) 


## Step 2 - create another user
I created another user and after inorder to try to get access to the first users repo that I created, didnt work.
But I found out that:
<img width="814" height="470" alt="image" src="https://github.com/user-attachments/assets/f77569b5-9c7e-40d2-a8cc-409afa651e80" />

I can clone the repo and edit it, maybe there is a code injcetion becuse our repo is saved on the servers cloud.






## Step 3 - understand what is a webhook 
<img width="796" height="198" alt="image" src="https://github.com/user-attachments/assets/3c6a622c-e394-48c1-877d-fbd00c67af99" />



## Step 4 - explore given files

<img width="796" height="198" alt="image" src="https://github.com/user-attachments/assets/9f7dbc12-fc02-467f-bf33-5ec10bb18f65" />

Now we know that there is a kind of 'admin' account. Looking for signs of the flag 

<img width="1520" height="171" alt="image" src="https://github.com/user-attachments/assets/ad268ce5-13b8-4c23-9f32-c8d4837a67e6" />
Thats why there were no sqli


## Yahooo

<img width="961" height="610" alt="image" src="https://github.com/user-attachments/assets/09a0174f-7436-4add-be34-d0aeafe7d1b1" />


We found a target finally 


So now we know that the flag is inside a README.md file, inside the {user}.git repo, 
So we need to get access to that repo, But when we do 'clone' we get: 

<img width="1419" height="228" alt="image" src="https://github.com/user-attachments/assets/393b2a53-15f9-46eb-a080-0eb7be2849e9" />

So we may need a webhook to provide us that data, or try to gain the access to get acess to the repo.

# Step 5 - view the webhook conditions

* webhook must be port 80 and none localhost(127.0.0.1)



  After looking more into it even if we upload our own webhook we dont really know what to do with it.


  # Step 6 - wireshark
  



