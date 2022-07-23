# Choose a host

If you just want to test out ComfyDNS, run these on your current computer. If you want to set it up for other computers to use, you should install it on an always-online device like a home server.

Like other DNS servers, it’s important to not run an open resolver on the open internet. Don’t run this on a VPS or other cloud host unless you know how to set up your firewall correctly.

Ideally, ComfyDNS should be installed on a device that’s behind your home router’s firewall.

You should also consider setting up nginx to serve the web UI over HTTPS.

# Installation requirements

ComfyDNS uses Docker to make installation easy. It should be installed and running on your install host. Consider using [this guide](https://docs.docker.com/engine/install/debian/) if you are using Debian.

# Install steps

1. Docker pull:

```
docker pull comfydns/comfydns:latest
```

2. Docker run:

```
docker run -it --name comfydns \
  -v comfydns-data:/opt/comfydns/ \
  -p 53:53/tcp \
  -p 53:53/udp \
  -p 8080:3000/tcp \
  -e COMFYDNS_UI_PASSPHRASE=changeme \
  comfydns/comfydns:latest
```

Change “changeme” to be a simple passphrase of your choosing. You’ll use this to both create user accounts and recover your account if you forget your password.


# Setup

There are two parts to setting up ComfyDNS.

1. Router setup: You need to change your router settings to tell your internet devices about your DNS server.
2. ComfyDNS server setup: You need to set up your first domain and add hosts to it.

## Router

All router models are different. You will be looking for a way to set the DNS servers that DHCP gives out. If you have a standard router given to you by your ISP, you can probably find its admin UI at either [192.168.1.1](http://192.168.1.1/) or [10.0.0.1.](http://10.0.0.1/) You should be able to find login details on a sticker attached to your router. This password is very likely NOT the same password you use to connect to your WiFi.

Once you’re in, look for settings for DHCP, and look for a series of text boxes that will let you set multiple DNS servers. It usually allows for at least two.

When you locate it, put the IP address of your ComfyDNS server in the FIRST slot. The other servers won’t matter much, I use 8.8.8.8 as a backup in case I ever need to take down my local hardware.

## ComfyDNS

1. Go to http://your-comfydns-server-ip-here:8080/
2. Using the passphrase you picked for COMFYDNS_UI_PASSPHRASE, create an account.
3. You can now add domains and configure ad blocking.