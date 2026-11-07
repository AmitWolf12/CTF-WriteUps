<img width="1612" height="60" alt="image" src="https://github.com/user-attachments/assets/9f971992-5e19-4f96-acc9-5821d1cbdef2" /># Given the backend and the frontend 

#### Lets check out the front end.
I loged in using ```password: user``````username: user```
Found in local storage: 
<img width="1273" height="317" alt="image" src="https://github.com/user-attachments/assets/6b363f06-21d5-4df0-801e-61f0c202cbe8" />

And After more reaserch we found: 
<img width="1278" height="685" alt="image" src="https://github.com/user-attachments/assets/9d2be3a1-b9a0-4391-b45e-d3b9f9e2b811" />
Meaning that the signing key for the JWT is ```"1234"```

<img width="1287" height="606" alt="image" src="https://github.com/user-attachments/assets/6d584dd5-7b1f-437a-a274-cb6d2f9154f8" />

We know how the JWT is built. 
Now we need to know What values represent admin(role+userID) 

And here is more proof that we need to corrupt the JWT: 
<img width="1536" height="397" alt="image" src="https://github.com/user-attachments/assets/756aa72b-35ab-4879-9f0b-34a09fadc273" />

Explanation: 
The user Reauthenticates and then the server does nothing against checking if the role was changed apropiatly.
So because there are no filters on the JWT so we can just exploit that and chagne our role to admin.

Afer exploring the FileSystem I found a DB:

<img width="442" height="232" alt="image" src="https://github.com/user-attachments/assets/74b18e8c-f103-47e1-80f2-47257f7dbc4e" />

This explains the roles: 
```
Free - 1
Basic - 2
Premium - 3
Admin - 4
```
The roles have: ```map<RoleName, int value>``` => Or just a hashmap where value is value and key is roleName

Now we know how role works, Lets checkout UserID next.
After deep search the userID is irelevent 



# My current credentials:
<img width="1862" height="715" alt="image" src="https://github.com/user-attachments/assets/1bc6b142-df5b-4019-8d91-62ebe0d68e8d" />

Now lets change the roles: 
<img width="1862" height="715" alt="image" src="https://github.com/user-attachments/assets/0a7ec6be-5548-4ceb-8968-83092e01bc85" />


<img width="1862" height="715" alt="image" src="https://github.com/user-attachments/assets/d2efdd68-71c6-4f22-83c3-6c1dabaa50fc" />


But the book dosnt load for some reason

<img width="1862" height="715" alt="image" src="https://github.com/user-attachments/assets/f093b67e-6ab5-4692-9f0f-4be540b3430d" />

As you can see it thinks that im not Admin, but it lets me go in to the admin pannel, so there is either a bug in the system of the Admin itself or i need to search more.

BookShelfConfig.java
<img width="880" height="926" alt="image" src="https://github.com/user-attachments/assets/e1290413-7623-4fc3-86f3-8637f40108e3" />

So for a admin accout we need:  ```role:"Admin",email:"admin"```
And the userID must be 2, because we can see that the user 'user' is created before user 'admin', and 'user' had id=1, so 1+1=2
<img width="880" height="926" alt="image" src="https://github.com/user-attachments/assets/57d7023a-e40b-40df-a9bc-3b4c2b55bcb9" />
<img width="1612" height="60" alt="image" src="https://github.com/user-attachments/assets/2e5abdfc-5fd5-40ce-bc98-0ebb13b08504" />
<img width="1591" height="327" alt="image" src="https://github.com/user-attachments/assets/76fbfdc3-1062-4c82-8081-773d33923301" />


flag: ```picoCTF{w34k_jwt_n0t_g00d_d7c2e335}```






