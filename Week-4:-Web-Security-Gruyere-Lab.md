# Part 2: Gruyere Sprint!
Now attempt to do as many of the Gruyere activities as you can (at least 10)! Have fun with the activities! And remember, don’t try this on normal websites. 
## A completed lab includes the following information for each challenge:
- A screenshot of every step you take to complete it
- Make sure to include a description with the screenshots so that I can understand what you did. 
- A screenshot of the result of your “attack.”
### Answers to the following questions:
- Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?
- What kind of impact could this vulnerability have?
- How would you fix this vulnerability?

### Challenge 1 File Upload XSS
- created HTML file: 
<img width="374" height="182" alt="{6DDCFAEB-BEE8-468E-A576-7F10DBA0C6BE}" src="https://github.com/user-attachments/assets/a3a5edc3-30e8-4608-a58d-3281da52a90e" />

- uploaded file to site: 
<img width="1206" height="260" alt="{93BFFAB3-9C10-4816-928C-95DB30F6421B}" src="https://github.com/user-attachments/assets/2b38cbdf-ca29-4bf0-9cc8-7bcfc082908a" />

- after uploading file, it took me to this new webpage:
<img width="873" height="227" alt="{8205B314-B9E3-47B2-BB2F-A108F1B8E1C0}" src="https://github.com/user-attachments/assets/13ea56eb-0b8a-48d8-b0be-1b74ce9da40a" />

### Challenge 2 Reflected XSS:
- created HTML file:
<img width="303" height="183" alt="{440882B9-23B4-4E10-B8FE-0C56FD38FD5D}" src="https://github.com/user-attachments/assets/815a9535-6b51-431d-b8b8-5d60e6f89bfa" />

- file uploaded to site:
<img width="1174" height="170" alt="{69A3D16F-1C4C-48D3-9328-B3F3F2482818}" src="https://github.com/user-attachments/assets/f3ca6276-f212-4ef7-9322-8a225aae48f0" />

- alert worked:
<img width="710" height="235" alt="{B0F88183-6E06-45CD-A583-10976D2D3E3A}" src="https://github.com/user-attachments/assets/029853b4-d3dd-4f8f-8597-e5446bac968a" />

### Challenge 3 Stored XSS:
- script 3 created
<img width="687" height="275" alt="{B3B23C86-96FD-4630-BE5C-AC9F9013106E}" src="https://github.com/user-attachments/assets/b8ba2489-8172-428a-9df8-116fcc0d33ef" />

- HTML file uploaded:
<img width="1204" height="181" alt="{B816C366-B6F8-4878-9EC1-AE610276A237}" src="https://github.com/user-attachments/assets/0c7e49de-6493-4d61-92d3-327a755c749e" />

- website after the script is injected. This pop-up appears when the cursor is over the 'read this' text:
<img width="1022" height="284" alt="{DF7CA3BF-CD5A-4183-8849-392E0AB290AB}" src="https://github.com/user-attachments/assets/befb2135-95e3-4c1b-ae3c-db8172c5220b" />

### Challenge 4 Elevation of Privilege:
- before privilege elevation

<img width="513" height="88" alt="{F24333E4-2438-4A98-B3BF-8432F4587863}" src="https://github.com/user-attachments/assets/efef61fb-9e0f-4b09-8334-d2c253a206e5" />

- After elevating my account's privileges, I can manage the server

<img width="1123" height="209" alt="{944CBD30-7B55-4AAC-B2B6-1267EDAB5648}" src="https://github.com/user-attachments/assets/cbcb29ba-0ec3-4a31-ba86-b6fb938fcacd" />

### Challenge 5 Cross-Site Script Inclusion XSSI
- created an HTML file to run a script to read someone else's snippet

<img width="613" height="187" alt="{B1336668-8A4D-4B15-BF7A-FEE2577D4A1C}" src="https://github.com/user-attachments/assets/1a22d431-be66-4b23-92d2-657bce90943a" />

- I was able to find the private snippet, but the pop-up feature does not work:

<img width="1275" height="85" alt="{7B4DB186-FE80-4188-95F7-6CEE2DFB15ED}" src="https://github.com/user-attachments/assets/b0e31951-56dc-40b1-afa6-18d1a078aac8" />

- This shows that I found the secret snippet, but the pop-up feature is faulty.

### Challenge 6 DoS - Quit the Server
- While logged into a non-administrator account, I was able to quit the server, which should not be possible

<img width="482" height="116" alt="{9A1F9D74-A52B-41EF-8E54-5D215EC285DD}" src="https://github.com/user-attachments/assets/80b93d04-f0b3-490b-964c-6f842ec304fa" />

- This screenshot shows I have two admin tabs on this account

- By requesting 'quitserver', I stopped the server with no admin privileges:

<img width="743" height="234" alt="{C222AB30-BA74-4974-BC4F-C9AE81211AF7}" src="https://github.com/user-attachments/assets/5bed3be6-37b9-445d-a71c-ce3aaf60ace6" />

### Challenge 7: DoS - Overloading the Server
- created a new account named '../resources'.

<img width="508" height="179" alt="{31E47104-D43B-49A6-8932-1DD328E751DD}" src="https://github.com/user-attachments/assets/474bf879-4e48-4c2d-a228-5f1d1b09e363" />

<img width="455" height="107" alt="{A588DAB1-56DB-4532-93CC-4B39264A9DAD}" src="https://github.com/user-attachments/assets/de0bd03d-fccb-4f69-b79d-801279bc9aa4" />


- By creating the .gtl file I crashed the server

<img width="784" height="363" alt="{C90205C3-0E6F-4003-BCF9-FA9CDF0E82BF}" src="https://github.com/user-attachments/assets/3b7a7d0d-2d53-43a5-bdc1-c6902fef1eca" />

### Challenge 8 Info Disclosure #1
- By navigating to this link: https://google-gruyere.appspot.com/674191974565095601817949015504983248101/dump.gtl
- This allows me to access the database for that account

<img width="1015" height="715" alt="{AE34741C-C68D-449A-AC2F-3691C11C2E04}" src="https://github.com/user-attachments/assets/f159734c-dfab-4394-b36a-0fd4a4e6d4af" />

- This shows how easy it is to access unprotected databases of running servers. info can be gathered like usernames and passwords, secret snippets, and more.

### Challenge 9 AJAX Vulnerabilities
- by creating a new account named 'menu-right' this allowed me to create a new snippet including: <a href='https://evil.example.com/login'>Sign in</a>
| <a href='https://evil.example.com/newaccount.gtl'>Sign up</a> to create a fake sign in page where victims can enter their creds to a dummy site.

<img width="323" height="71" alt="{43FC5C39-ADF6-4807-A0B6-44EFB3997368}" src="https://github.com/user-attachments/assets/0dc712a3-0037-4f5f-a375-e30043b997e8" />

- this is the code in action 

<img width="1170" height="73" alt="{78AB9750-6EA7-4CB7-B026-3D09BE94D578}" src="https://github.com/user-attachments/assets/2aa7ba6a-37d1-4748-81da-1ae42efa3d2d" />

- this shows the evil website where i can steal login creds:
<img width="832" height="639" alt="{BAF09D1F-794F-4E63-BE10-EE18188AD16D}" src="https://github.com/user-attachments/assets/3c492238-bcce-4137-b53f-05c823d53dd5" />

### Challenge 10 cookie manipulation
- by creating a user names 'foo|admin|author' am able to make the account 'foo' and administrator account

<img width="486" height="90" alt="{449C95FE-7A15-4C7F-9B69-CC9F26F759CF}" src="https://github.com/user-attachments/assets/a094b0dd-e021-48be-81b5-2ca07dcad96a" />

- this is very important to note that because of the sign in parameters accounts can be created that bypass security features.


