# vault-door-6
we are given:
<img width="248" height="173" alt="image" src="https://github.com/user-attachments/assets/1b7646f6-e9a3-47af-baf6-9694e4acf141" />

First: all values inside `myBytes` are hex => `bytes.fromhex(<hex_val>).decode('utf-8')`

We are given the condition:
`
if (((passBytes[i] ^ 0x55) - myBytes[i]) != 0) {
                return false;
            }
`
resulting in if the res is zero then not good.

The encode order is as so:
1) Hex encode
2) XOR with `0x55` value

so reverse order must be:
1) Hex decode
2) XOR each value with `hex_decode(0x55)`

we couldve also done it as so:
1) XOR each value with 0x55
2) DeHex

Just easier in python to do the first way in my opinion 

So to the Script: 
<img width="292" height="284" alt="image" src="https://github.com/user-attachments/assets/4e1251ea-a3ee-4c2a-9b06-600b75e87282" />


Flag: `academy{n0t_mUcH_h4rD3r_tH4n_x0r_0cb705e}`
