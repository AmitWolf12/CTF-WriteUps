# Old-15 CTF
## First approach - view the given source 
<img width="1002" height="899" alt="Screenshot from 2026-08-10 11-36-01" src="https://github.com/user-attachments/assets/041c743a-09d3-4ac2-ad03-f611e8e2af63" />

* In the picture we can see that the ./confing.php file, takes our cookie and uses it.
* Because I see that The server uses cookies I go view the cookie for possible future decode.

  ### Understanding - I see that there Are two cookie
  <img width="838" height="51" alt="image" src="https://github.com/user-attachments/assets/0020eed1-1d88-415d-925b-0176006a564d" />

* USER + PASSWORD

### Back to the given source code 
<img width="1002" height="899" alt="Screenshot from 2026-08-10 11-36-01" src="https://github.com/user-attachments/

As we can see the server initializes a user with id: "guest" and PW: "123qwe". 
* NOTICE: notice that the server base64 encodes the same string's 20 times.
```PHP
  if(!$_COOKIE['user']){
  $val_id="guest";
  $val_pw="123qwe";
  for($i=0;$i<20;$i++){
    $val_id=base64_encode($val_id);
    $val_pw=base64_encode($val_pw);
```


### Next Piece of Code:
```PHP
$val_id=str_replace("1","!",$val_id);
  $val_id=str_replace("2","@",$val_id);
  $val_id=str_replace("3","$",$val_id);
  $val_id=str_replace("4","^",$val_id);
  $val_id=str_replace("5","&",$val_id);
  $val_id=str_replace("6","*",$val_id);
  ...
```
we can see that the server replaces some charachters with other charachters

### Building the Cookie
```PHP
  Setcookie("user",$val_id,time()+86400,"/challenge/web-06/");
  Setcookie("password",$val_pw,time()+86400,"/challenge/web-06/");
  echo("<meta http-equiv=refresh content=0>");
  exit;
```
We can see the server is building us the cookies with the time factor

## Next Code - decode 
<img width="1072" height="864" alt="image" src="https://github.com/user-attachments/assets/a75e51e1-f632-40b2-b9f2-5d41041fdcb9" />
* From the code we can see that the server takes the cookie, decodes it, and checks if the cookies contain the ADMIN user

# SOLUTION - PHP
* Just copy the encrupt code that was given by the server

# SOLUTION - Python
### 1) Build a encode script in python that creates me those cookies 
### Workflow of the script: get ID+PW -> base64 20 times -> do the replace functions -> add the time factor -> output the cookies

### 2) Enter the cookies into the server, refresh page -> BOOM the FLAG

## Python Scrip 
```PYTHON
import base64


def encode_cookie(value):
    value = value.encode("utf-8")

    for i in range(20):
        value = base64.b64encode(value)

    value = value.decode("utf-8")

    value = value.replace("1", "!")
    value = value.replace("2", "@")
    value = value.replace("3", "$")
    value = value.replace("4", "^")
    value = value.replace("5", "&")
    value = value.replace("6", "*")
    value = value.replace("7", "(")
    value = value.replace("8", ")")

    return value


def createUserCookie(user_id):
    return encode_cookie(user_id)


def createPasswordCookie(password):
    return encode_cookie(password)


def main():
    user_id = input("Enter the User ID: ")
    password = input("Enter the User PW: ")

    user_cookie = createUserCookie(user_id)
    password_cookie = createPasswordCookie(password)

    print("User Cookie: " + user_cookie)
    print("Password Cookie: " + password_cookie)


if __name__ == "__main__":
    main()
```


<img width="989" height="434" alt="image" src="https://github.com/user-attachments/assets/1241f8aa-632d-49f7-b629-0238a49e7702" />
