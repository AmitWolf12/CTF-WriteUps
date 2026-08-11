# We Are given a Given a google forms site


## Step 1 - enter input 
<img width="1012" height="304" alt="image" src="https://github.com/user-attachments/assets/58f332d6-2748-4a42-b3f3-48dc8b808587" />


The form is asking "Do you want to flag?", if we press "yes" then the form response is "Must choose 0 options".
I tried exploring paths above the current url with no success, I get Either status codes 400\405... 


## Step 2 - Suite and to capture a submission request

<img width="1473" height="582" alt="image" src="https://github.com/user-attachments/assets/34a9140b-600c-415c-af3b-53e91fcd3f64" />

Notice: 

``` /logwarnings?warning=Navigation%3A%20invalid%20response&metric=CLIENT_VALIDATION_FAILED ```

So I chagned the values from Invalid to valid

``` /logwarnings?warning=Navigation%3A%20valid%20response&metric=CLIENT_VALIDATION_PASSED ```
And then sent the request again: 

<img width="1473" height="582" alt="image" src="https://github.com/user-attachments/assets/d33ca0d4-04d8-4e0d-a69f-33c1a41fe07c" />

code response: 204 - meaning the request was good but there are no values to return  back

## Step 3 - inspect html code 
* First read Header 

<img width="1163" height="252" alt="image" src="https://github.com/user-attachments/assets/a398312c-2835-4989-a872-8ca65ddac37e" />


Found Noting here.


## Intuation - my intuation is saying that I need to check the html code and change values so that the submission reqeuest will be valid.

Start Inspecting the code 

<img width="1607" height="878" alt="image" src="https://github.com/user-attachments/assets/09420758-a554-4548-b24f-a618a4de6260" />

I use the inspect tool to get to the "submit" values" 
Then I started looking for any vairbles that may hint any juicy values that I can change. 

<img width="1695" height="458" alt="image" src="https://github.com/user-attachments/assets/3fef668d-f71c-4d51-ba19-e36cbababb6c" />

After that I found this juicy vairble ```var FB_PUBLIC_LOAD_DATA_``` 

After reading it I found the flag here:

<img width="792" height="249" alt="image" src="https://github.com/user-attachments/assets/5caedb1e-a162-46ae-8b1c-df8062a46370" />







