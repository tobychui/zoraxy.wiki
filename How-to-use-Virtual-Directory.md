# What is Virtual Directory

A virtual directory is a mapping in a web server (like IIS) that points to a physical folder on your system but appears as part of the website’s URL structure. To use it, you create the virtual directory in the server’s management console, assign it a name, and link it to the folder containing your content. This lets you serve files from different locations without moving them into the main site directory. **It is not Nginx Location**.

## When to use Virtual Directory?

You should use a virtual directory when you want to serve content stored outside your main web root, such as shared resources or files on another drive, without duplicating them. They’re also useful for organizing large sites into logical sections. **Note that not all open source server application support Virtual Directory and no, it doesn't work like Nginx Location.**

## Example Usage

This is a common confusion from people who switch from Nginx to Zoraxy. **Zoraxy Virtual Directory is not Nginx Locations**, it works more closely to Apache Alias or IIS Virtual Directory (which this design was referenced from).

For clarification:

```
# Virtual Directory Settings
/api -> 192.168.1.183/api

# Will resolves to
/api/v1/sessions -> /v1/sessions

# After remove /api from Virtual Directory Settings
/api/v1/sessions -> /api/v1/sessions
```

Here are a few more examples
```
Host: example.com -> 192.168.0.1
VDir: /foo/bar -> 192.168.0.100/resources

# For Virtual Directory, link in brackets are rewritten path prefix so it resolves correctly on your upstream if use properly
/foo/bar/image.png -> (192.168.0.100/resources)/image.png
/foo/bar/js/myscript.js -> (192.168.0.100/resources)/js/myscript.js
/foo -> (192.168.0.1)/foo

# For Location type logics, this will become
/foo/bar/image.png -> (192.168.0.100/resources)/foo/bar/image.png
/foo/bar/js/myscript.js -> (192.168.0.100/resources)/foo/bar/js/myscript.js
/foo -> (192.168.0.1)/foo

# this is why you need proxy_pass in Nginx, which is another story and I am not covering it here.
```