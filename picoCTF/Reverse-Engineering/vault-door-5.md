# vault-door-5

We are given:

<img width="374" height="269" alt="image" src="https://github.com/user-attachments/assets/e5d7cc67-465a-4c9d-8896-84e9c657e17e" />

As we can see there is Base64 encoding going on at `base64Encode(byte[] input)` function.

And we have `urlEncode(byte[] input)` that gets a buffer and we change it somhow.

### In the main function:
<img width="292" height="94" alt="image" src="https://github.com/user-attachments/assets/a2120dad-a5a2-457e-918b-46fa799f011f" />

We are given the hash that we must equal to.
`
    "JTYzJTMwJTZlJTc2JTMzJTcyJTc0JTMxJTZlJTY3JTVm"
    + "JTY2JTcyJTMwJTZkJTVmJTYyJTYxJTM1JTY1JTVmJTM2"
    + "JTM0JTVmJTY1JTMzJTM0JTMwJTYzJTMzJTY1JTY0"
`

and we see the workflow;

1) UrlEncode
2) Base64 encode


So inorder to reverse we must:
1) Base64 decode
2) UrlDecode


# Step 1 
We must base64 decode so: 
`
%63%30%6e%76%33%72%74%31%6e%67%5f%66%72%30%6d%5f%62%61%35%65%5f%36%34%5f%65%33%34%30%63%33%65%64
`

# Step 2 
We must url Decode so we need to build a script that will do so:
first we must understand the structure of the `%%%2x`, that mean that anything we give it will turn out to a hex that starts with a %.
so we must remove the '%' and then dehex.

<img width="527" height="148" alt="image" src="https://github.com/user-attachments/assets/aa0c43cb-5d1e-4f55-8f6b-3a94c842ce53" />


Flag: `academy{c0nv3rt1ng_fr0m_ba5e_64_e340c3ed}`



