# vault-door-4

We are given:


<img width="320" height="152" alt="image" src="https://github.com/user-attachments/assets/7d0cf5f9-e0ad-4e1d-b950-bb2b69841a02" />

As we can see I identified that the "values" at each index is a diffrent encoding, first 8 bytes are ascii, then hex, then octal(base 8), then regular char's

So we just build a script that will reverse this encoding:

<img width="761" height="254" alt="image" src="https://github.com/user-attachments/assets/b8f4b20b-b841-4931-a221-d252a496d78a" />


Flag: `academy{jU5t_4_bUnCh_0f_bYt3s_2a84ec9f20}`
