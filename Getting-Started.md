Here is a quick tutorial to get your Zoraxy up and running to serve your self-hosted site.

If you are having issues with the docker version of Zoraxy, see [here](https://github.com/tobychui/zoraxy/wiki/Zoraxy-in-Docker-with-Portainer-and-Nginx-as-examples).

## 1. Get Zoraxy
Visit the [release page](https://github.com/tobychui/zoraxy/releases/) and download the version that matches your server's OS and CPU architecture. 

**For those who are not experienced with networking in a dockerized environment, DO NOT use the docker version. Most of the Zoraxy functions are automated based on different kinds of protocol sniffing logic and usually require direct access to the networking interface and the original (unmodified) request. Zoraxy will still work in docker with incorrect network settings, but you might see unexpected routing/access control behavior or incorrect statistics.** 

## 2. Setup system daemon for Zoraxy
If you are using Linux, system daemon can be set up using systemctl. You can follow the steps mentioned [here](https://github.com/tobychui/zoraxy/wiki/FAQ---Frequently-Asked-Questions#create-a-systemd-service-for-zoraxy) to create the service file.

If you are using Windows, you can first create a desktop shortcut for Zoraxy and move the shortcut inside your `startup` folder. Afterward, when your computer finished startup, Zoraxy will also be started automatically.

## 3. Setup User Account
By default, Zoraxy management ui (webmin UI) will be listening on port 8000. Open the port 8000 with a modern browser with your server IP address (e.g. if your server is located at `192.168.0.100`, open `http://192.168.0.100:8000` in your browser)

Afterward, you will see a new account registration interface. Enter your administrator username and password and click confirm. Next, you can login to your Zoraxy using your newly created account.
![圖片](https://github.com/tobychui/zoraxy/assets/24617523/004eed40-a127-4f0d-b941-37e7e64520c1)

After your account is setup and logged in, you will see the Zoraxy management interface
![圖片](https://github.com/tobychui/zoraxy/assets/24617523/61eb1498-179a-4859-984f-dacd7beb0777)

## 4. Setting up your host in Zoraxy
Let's assume your DNS has already been configured to point a certain domain to Zoraxy. If not, you should go to your DNS provider and create an A record that points to the IP address of which your Zoraxy is hosted. Here is an example where the `93.184.216.34` should be changed to your server's (public) IP address and `example.com` is your domain.
Name | Type | Data | TTL | Class
-- | -- | -- | -- | --
example.com | A | 93.184.216.34 | 86400 | IN

_If you are hosting Zoraxy behind a NAT, remember to port forward the required ports (usually port 80 and 443) on your router to your server that is hosting Zoraxy._

By default, Zoraxy listens to port 80 (default http port). You can check if Zoraxy is working by visiting `http://server_ip_here/` and you should be able to see the Zoraxy built-in static web server.
![圖片](https://github.com/tobychui/zoraxy/assets/24617523/4ff33a5e-46be-4a65-988a-923dba0e9eca)

If no, please make sure your Static Web server is enabled and the default site is set to "Internal Static Web Server"
![圖片](https://github.com/tobychui/zoraxy/assets/24617523/ee8a537a-c4a4-4c53-b8be-8603441e24f5)

![圖片](https://github.com/tobychui/zoraxy/assets/24617523/a2739ae9-4480-4bd5-9af2-723e64091115)


If everything is working, once you enter your domain name into your browser and connect to it using HTTP (e.g. `http://you_domain.com`), you should be able to see the static web server page identical as what you would see when visiting your server via LAN IP address (e.g. http://server_ip_here/`)

## 5. Setting Up Subdomain
Let's say you have another web server in LAN with LAN IP `192.168.0.101` providing another web server at port `8080` which you want to expose using a subdomain (e.g. http://arozos.example.com). Also let's assume you already have a subdomain CNAME record set in your DNS provider that points to the A record of your domain which looks something like this
Name | Type | Data | TTL | Class
-- | -- | -- | -- | --
example.com | A | 93.184.216.34 | 86400 | IN
arozos.example.com | CNAME | example.com | 600 | IN

Then you can tell Zoraxy how to route traffic when visitors are coming from arozos.example.com. To do that, you first go to `Create Proxy Rules` > Fill in all the information > Create Endpoint and fill in the information as follows.
![圖片](https://github.com/tobychui/zoraxy/assets/24617523/6e03b988-6b1c-4cf6-81fe-bc5b856f7324)

* If your service requires TLS connections (i.e. you must connect to it using https://), check the "Proxy Target requires TLS Connection" options.
* Sometimes, these services might also use a self-signed certificate. In such case, you will also need to open the "Advanced Settings" dropdown menu and select the "Ignore TLS/SSL Verification Error" option.
* Websockets are automatically proxied using header sniffing detection. You do not need to setup websockets manually and Zoraxy will decide when to switch to websocket for you.

![圖片](https://github.com/tobychui/zoraxy/assets/24617523/6636b7f7-c601-4c79-bad8-849748d7fe0f)

After the setup is completed, you will see your subdomain being registered in the HTTP Proxy List as follows.
![圖片](https://github.com/tobychui/zoraxy/assets/24617523/8aeab10a-3c5e-4ad4-81b2-cd3f9399533a)

## Setting up TLS / SSL certificate for your site
To set up TLS/SSL certificate for your site, you can go to the TLS/SSL certificates tab. Scroll to the bottom of the page and click on the "Open ACME tool".

![圖片](https://github.com/tobychui/zoraxy/assets/24617523/443a882b-0cee-45d2-b1a9-7321b5aebadc)
 
Next, you will need to fill in the ACME Email with your own network manager email, click "Save" and click "Enable Certificate Auto Renew".

![圖片](https://github.com/tobychui/zoraxy/assets/24617523/243c8ab3-ab7f-495a-9fb1-b91c1bab7bea)

Then, go to "Generate New Certificate" at the bottom of the snippet, enter your domain name(s) and click "Get Certificate". 

![圖片](https://github.com/tobychui/zoraxy/assets/24617523/2cb56ce7-2b4a-4172-896d-aa65e94a095e)

If you have multiple (sub)domain names, you can also add them with comma "," as separator. In the matching rule name, use the longest common suffix for all your domains. In the example below, `example.com` is used as Matching Rule for subdomains `s1.example.com`, `s2.example.com` and `s3.example.com`. 
![圖片](https://github.com/tobychui/zoraxy/assets/24617523/6c97321c-7a55-45b2-b804-8139b34368a6)

Certificate generation will take a few minutes. After it is completed, you can go to the "Status Tab" and enable "Use TLS to serve proxy request" and change the Inbound Port to 443. Usually, it is recommended to enable "Enable HTTP server on port 80" and "Force HTTP to HTTPS redirect" unless your ISP is blocking port 80 inbound access to your server.

![圖片](https://github.com/tobychui/zoraxy/assets/24617523/8b9bbd3f-37d2-4c9d-9493-47f6f92009f8)

Now, you should be able to visit your site with `https://arozos.example.com` and see a valid TLS certificate being loaded. If you see a self-signed certificate, this means your "Get Certificate" steps were not successful. You might want to use the HTTPS wizard and try to debug your networking issues. You can find the link to the build in HTTPS wizard under the "Get Certificate" button.

![圖片](https://github.com/tobychui/zoraxy/assets/24617523/81abae39-15b1-4a8c-8f59-25f02ce308fa)


