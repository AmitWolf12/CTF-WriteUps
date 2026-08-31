<img width="1067" height="268" alt="image" src="https://github.com/user-attachments/assets/048cb394-795d-4110-951c-8ee90346750b" />

# 1) First we understand the UI 
<img width="491" height="386" alt="image" src="https://github.com/user-attachments/assets/f4f86a23-af69-4e04-9ffe-cc94aef1285f" />


title says SQLI so we 99.9% sure that we will need to build a sqli script.


# 2) Explore the given back end

The important part is: 
<img width="1506" height="385" alt="image" src="https://github.com/user-attachments/assets/f9bb8947-7996-481e-bdef-66b177a71722" />

So we need to understand the script: 

1) firstly I notice that we need to give the id=admin because of the line-> ``` if($result['id'] == "admin") solve(45); ```
2) The construction of the sql query is:
   ```
   $result = mysqli_fetch_array(mysqli_query($db,"select id from chall45 where id='{$_GET['id']}' and pw=md5('{$_GET['pw']}')"));
   ```
   we give the id, and the server takes the pw and md5's it.
   So from logic we can understand that we need to manipulate this query, we probably need to give in id that is admin and then add          because we canot brute force an md5 we will need to do an ``` ' OR '1'='1 ``` or something like that on the query.

```
if($result){
      echo "hi {$result['id']}";
      if($result['id'] == "admin") solve(45);
 }
    else echo("Wrong")
```

Explanation: 
If the result of the query is empty then we send a "Wrong" message error, if it had a value and the id=admin, then we give the flag (aka solve(45)).


# 3) Now lets understand the 'function' code 
'function' code - the code that actually touches the input of the user 

```
$_GET['id'] = addslashes($_GET['id']);
    $_GET['pw'] = addslashes($_GET['pw']);
    $_GET['id'] = mb_convert_encoding($_GET['id'],'utf-8','euc-kr');
    if(preg_match("/admin|select|limit|pw|=|<|>/i",$_GET['id'])) exit();
    if(preg_match("/admin|select|limit|pw|=|<|>/i",$_GET['pw'])) exit();
```

###### addslashes
<img width="999" height="511" alt="image" src="https://github.com/user-attachments/assets/3fd18694-97c6-46f1-b26f-8c8dbaa182de" />
Function explanation: 
The function searched for four charecters:
 - '
 - "
 - NULL
 - \

If the function sees anyone of these chars it adds a \ before it(argo the name addslashes comes from the adding of slashes) 

We found a vulnerability! 
<img width="1002" height="519" alt="image" src="https://github.com/user-attachments/assets/dc040742-b195-478d-b621-5580e4cbb429" />
Explanation: 
can be found here: https://www.youtube.com/watch?v=_ay4RyGzduw&t=165s

###### mb_convert_encoding
<img width="1041" height="123" alt="image" src="https://github.com/user-attachments/assets/711768de-6ba8-469e-8a50-ed7f0e9d93b7" />

perametrs:
<img width="1067" height="268" alt="image" src="https://github.com/user-attachments/assets/42dbddd0-8241-4988-811a-9172a08713c9" />

Explanation: 
The mb_convert_encoding function gets a string and returns a string from a diffrencer char encoding that is based on the given string.

###### preg_match
<img width="1067" height="268" alt="image" src="https://github.com/user-attachments/assets/a5eb8621-9ace-4e0e-a205-119bca84bb68" />
Explanation: 
Basicly what it does is gets the pattern and a string, and checks if the patters is shown in the string.


So from the given code: 
``` if(preg_match("/admin|select|limit|pw|=|<|>/i",$_GET['id'])) exit(); ```
If we enter anyone of these chars then we get an ```exit()``` function.



# Test: 
<img width="1081" height="424" alt="image" src="https://github.com/user-attachments/assets/4cd7c966-1277-46aa-b874-06c16f861d4c" />

Working!, we didnt hit a "Wrong" message or anything like that.

Lets work! 

# 4) Bypassing 
First we need id='admin' 
So we need to build the name 'admin' inside the code 
we cant do ```'ad' || 'min' ``` because the will result in => ``` \'ad\' || '\min'\``` witch is not good at all.



After more reaserch I found that the function addslashes() is vuln for multy-btye input 
Meaning that if I add a multipyte char, the addslasges add a slash to that char but because its a multibyte the SQL will read it all as a special char and not even notice the added \ (brilliant btw)



multipyte:
<img width="1081" height="424" alt="image" src="https://github.com/user-attachments/assets/08bb4e51-563a-4d87-b197-585b178c6616" />




## 1) Now lets built the payload: 
given: ``` "select id from chall45 where id='{$_GET['id']}' and pw=md5('{$_GET['pw']}')"```
I want to add: 
``` SELECT id FROM chall45 WHERE id='admin' and pw=md5() or 1='1'='1' -- -#```

Thats the dream payload, now lets built it!!

First try:
<img width="1079" height="567" alt="image" src="https://github.com/user-attachments/assets/76b3339e-31ed-43be-bd35-896dcd48daab" />

Result: "Wrong" 

Meaning we passed the filters, its just the code isnt good.
And after more research I saw that we arent even giving to mind that the mb_byteConvertor is there, meaning that all the byte are being converted back to EUA-KR, so we need to send special char from the EUA-KR UTF group.


The correct payload is: 
```%aa%27%20OR%20id%20LIKE%200x61646d696e%23```


<img width="1417" height="772" alt="image" src="https://github.com/user-attachments/assets/e4546e1c-fa3c-4b73-93bd-2cf4e63c31df" />














