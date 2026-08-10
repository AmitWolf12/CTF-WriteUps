Given 
<img width="1402" height="846" alt="image" src="https://github.com/user-attachments/assets/41b87013-73b9-46b7-9aee-9879706fa926" />

* I looked at page source, nothing there.
* Checked for any hints in the website's context found uesr: admin1111

# Intuation
* When I pressed admin once, his score incresed by one
  <img width="550" height="66" alt="image" src="https://github.com/user-attachments/assets/3b438307-08c0-45a2-af87-0d0ad4b1c8a8" />

* when I pressed him again:
  <img width="550" height="66" alt="image" src="https://github.com/user-attachments/assets/8d3fa1d9-d8be-4ffc-a60d-9e840778bc38" />

## So my guess is that we must get admin1111 to 100/100 votes 


# NOTICE: 
* If we check the cookies on the first press we can see tat there is only PHPSESSID(not intresting), but when we press the second time
* we see:
  <img width="632" height="59" alt="image" src="https://github.com/user-attachments/assets/6db3439b-6a9b-4b27-b6d6-913e021ccb11" />

* What Happens if we remove that cookie and 'vote' again? answer:
<img width="995" height="254" alt="image" src="https://github.com/user-attachments/assets/fbfc5747-36ca-4b5a-8cfd-0db872869a61" />


# SOLUTION OPTIONS:
### 1) We can vote manualy - repeat process 96 times(admin starts with 4 votes) 
### 2) We automate the process 

# Clearly we choose the cooler way!(manualy!)

## 1) 
<img width="1047" height="634" alt="image" src="https://github.com/user-attachments/assets/1647890a-38fb-482e-aea1-dc04c2e44613" />
when we vote the url is: https://webhacking.kr/challenge/code-5/?hit=<user>

## 2) 
send a request to that url, and send without the vote cookie, only the PHPSEESID(to identify us as a valid webhacking.kr user)

```python
import request
```










