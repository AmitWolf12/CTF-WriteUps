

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



   
