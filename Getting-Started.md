### Demo TOC

[Install Linux or macOS](#linux-and-os-x)  
[Run Web Demo](#web-demo)  

There is no official product yet, this page focuses on how to run our demo.

### Linux and OS X

Install and configure per these [instructions](Getting-Started-Linux).  

### Web Demo

As of 0.9.6 the demo supports multiple domains. TODO...

TODO hosts file?

Run in foreground (as opposed to as service)

```
#cd /dcraft/demo
#./foreground.sh demo
```

Look for the message "Hub entered Running state"

TODO

Navigate your Chrome or FireFox browser to https://localhost:4443/.  "localhost" maps to your root domain, so you may login as:

- "root" for User
- "song47" for Password

But you may also use other domains assuming you configure them with your DNS server or in your `hosts` file. Login as any valid user for that domain - as long as you are using "localhost" then only users for the root domain are valid.

Test file uploads and downloads via the web interface. 
