# Options: 
## 1) Blind SQLI 
## 2) view Page source and mabye No SQLI valun

### Page source: 
<img width="1224" height="527" alt="image" src="https://github.com/user-attachments/assets/f92f35c0-f710-43ab-9b82-bac1271bc0db" />

* Importand Code:
```javascript
function sub(){ if(login.pw.value==unlock){ location.href="?"+unlock/10; } else{ alert("Wrong"); } }
```
* NOTICE: that if the the login.pw(the user input I assume) == unlock, then we get the flag, else we get an alert(wrong)


# SOLUTION - Create the Unlock value 
### 1) intuation problem - integer overflow, because there are so many numbers and there is a * 99999 so it will be a huge number => solution print in chunks
I tried first without thinking about overflow, and it worked
<img width="705" height="514" alt="image" src="https://github.com/user-attachments/assets/7ea4c02e-376c-4e95-87a3-0d6c7a1e4750" />


Solved - took pic in delay
<img width="1076" height="348" alt="image" src="https://github.com/user-attachments/assets/f1e4972a-a8e2-4c51-a4c8-0fd43558e9de" />
