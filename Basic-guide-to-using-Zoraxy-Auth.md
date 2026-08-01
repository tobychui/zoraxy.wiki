# Zoraxy Auth

Zoraxy Auth is the build in SSO feature of Zoraxy, which offers something similar to Authentik or Authelia but with more minimalistic feature sets and no external dependencies.

## Setup Zoraxy Auth
### Enable Zoraxy Auth
Under Security -> SSO -> Zoraxy Auth, enable the Zoraxy auth server and fill in the domain that you plan to use for SSO login. Here is an example:
<img width="916" height="711" alt="圖片" src="https://github.com/user-attachments/assets/10bef420-1904-4ba5-9b18-bc1e943a87fc" />

### Add Users to Zoraxy Auth
You would want to add users to Zoraxy Auth so they can access the site behind Zoraxy Auth. To do so, select "Manage Users" buttons and setup the account for your user accordingly. 
<img width="1195" height="818" alt="圖片" src="https://github.com/user-attachments/assets/22750895-384e-4dc3-b904-2ce37a54f86d" />


### Setup Auth URL Proxy Rule
Setup a new HTTP Proxy rule that points to the Zoraxy Auth listening port. Here is an example: 

<img width="601" height="67" alt="圖片" src="https://github.com/user-attachments/assets/eec18988-92df-48c8-b285-dd0b931b298f" />

### Add Zoraxy Auth to a HTTP Proxy Rule
After that, select a HTTP Proxy rule that you want to add SSO support to, and in the Authentication Provider options select Zoraxy Auth

<img width="895" height="499" alt="圖片" src="https://github.com/user-attachments/assets/dfe6fc68-7e92-4dcd-a87a-1f2a22e4bcb2" />

Optionally, you might also assign a user permission to a Group Policy. If that is the case, you will need to first setup a Group Policy in the Group Policy tab and then proceed on creating the user.

<img width="1024" height="462" alt="圖片" src="https://github.com/user-attachments/assets/a42a9b04-36dd-4441-afef-a5622b0a90ed" />


## User Portal
To change password or setup a user pass key, first navigate to the `${auth_url}`(for example `https://auth.localhost`) and login, if you have already logged in, you can directly navigate to `/user` (for example `https://auth.localhost/user`) and afterward you will see an interface like this.

<img width="1383" height="571" alt="圖片" src="https://github.com/user-attachments/assets/6cf79880-2a42-4185-aaf9-b09842f17fd0" />

### Setting up 2FA
You can optionally setup 2FA using TOTP by scrolling to the 2FA section and create a 2FA key. 

Scan the QR code with your Authenticator App then following the on-screen instruction.
<img width="1172" height="727" alt="圖片" src="https://github.com/user-attachments/assets/0819fa84-7c03-43b5-aa9f-79b71f9db2e2" />

### Setting up PassKey
You can also choose to authenticate using a physical PassKey. Scroll to the Passkey section and follow on-screen instruction to register your passkey. Note that some system might require OS level authorization to make it works, so make sure your system administrator has this feature enabled.

<img width="1158" height="720" alt="圖片" src="https://github.com/user-attachments/assets/e67ad168-7526-47db-bb17-52addf971b4f" />



