# Given a google spread sheet 

# Step 1 - look into html code 
I tried to find any intresting text, or hints, didnt find a thing.
Meaning that i must explore Burp Suite or try to go up paths with the given URL.

# Step 2 - Burp Suite 
It wont work because there are actully no requests to send... duh

# Step 3 - Path traversal 
Nothing again, everything is access denied

# Step 4 - Find hidden flags
Maybe the ctf creator hid the flag making it white on top of a white background.
Didnt find a thing 

# Step 5(And 99.9% the solution) - understand the code 

when I pressed on the FLAG{??????????????????????????????????} I got: 

<img width="1310" height="243" alt="image" src="https://github.com/user-attachments/assets/a9dad3ae-14a3-4041-bf2d-4337a17a0c04" />

And After further search of what that means I saw that: 
REPLACE - function that gets a string values and replaces it into the original container according to index 
IMPORTRANGE - function that slices text 

# Intuation
So all we need to do is run the following code:
<img width="1207" height="54" alt="image" src="https://github.com/user-attachments/assets/19aba4b3-51d8-4cae-9fb2-988cce08886a" />

and then get the flag!!!!

using python...

Turns out that IMPORTRAGNE takes value from another form and loads it into this->_form(the one that is used in the IMPORTRANGE)
So I cant do anything with code.


# Problem - the code is running, but the REPT('?',19,-6) is ruining the result
So I found the place where FLAG{????????????????????} is placed, and found a value 'isEditable:false' so I turned to true 
enabling me to edit the form 
<img width="977" height="128" alt="image" src="https://github.com/user-attachments/assets/dc44db6f-f1d1-47b6-bd9b-9ffdc3d94536" />


<img width="1267" height="645" alt="image" src="https://github.com/user-attachments/assets/6b51d45d-8129-4c1c-ad37-935cfa86314b" />



# Intuation - we need to play with the code of that container inorder to load the right flag.



