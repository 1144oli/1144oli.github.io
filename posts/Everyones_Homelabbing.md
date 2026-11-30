---
title: Why is EVERYONE Homelabbing?
date: 22/11/2025 Last edited on 30/11/2026
---

## What is Homelabbing?
A homelab is a personal server used for learning, experimentation, and most importantly, self-hosting services. In recent years, this has become more and more popular, but especially in the past few months.

The graph below shows the Google Trends data for "homelab" since 2004.  
![Google Trends chart showing interest in homelab searches since 2004](/photos/googletrends.png)

## Why?
People homelab for lots of different reasons; however, I think the most popular is for freedom: freedom to own your own data and not have it on someone else's computer (the cloud). But really, homelabbing can do a lot more; from hosting your own Minecraft server, to having your own SMB share (like Google Drive), to even having your own MS Office hosted locally (Nextcloud). Everything is yours, you control it, you own it, and (if you set it up right) only you can see it.

## What do I use?
My homelab consists of Proxmox OS, which has multiple VMs and LXCs inside it. I use Proxmox as it keeps everything neat and tidy and lets me have a good overview of my whole system. It also makes SSH easier as I only need to use [Tailscale](https://tailscale.com/), and I have access to every service running separately with little overhead on my system.

### Zipline
I'll start with the LXCs. LXCs are lightweight containers similar to Docker; they only take a few minutes to set up. The community maintains lots of [Proxmox LXC Helper Scripts](https://community-scripts.github.io/ProxmoxVE/scripts), which are very useful for setting up almost anything you can imagine. Anyway, onto [Zipline](https://zipline.diced.sh/), which is an amazing photo/file sharing service. Personally, I've set it up with my domain as a subdomain so that I and others who I've given accounts to can automatically store photos, videos, and shorten links with total privacy. You can set it up using ShareX or, in my case, Flameshot so that screenshots are automatically uploaded to Zipline and then copy a link that can be embedded into Discord! Zipline is a very easy, beginner project that anyone with the slightest technical knowledge could set up in a matter of hours! I've seen the features that Zipline offers for free cost money on sites such as e-z.host; I would highly suggest this project. 

### Glance 
Glance is another LXC which is a dashboard. I have it set up so that it automatically directs me to the page when opening a new tab in my web browser. It's very customizable, allowing you to change pretty much whatever you want about it.

![Glance homelab dashboard screenshot](photos/readme-main-image.png)

### PiHole 
[PiHole](https://pi-hole.net/) is a DNS sinkhole; it provides network-wide advertisement blocking. I also have this set up on an LXC, and it provides an amazing dashboard to view all allowed and disallowed traffic and what devices are doing this. I would suggest this project to anyone starting out in the homelabbing world. It provides skills in DNS, LXC, networking, and most importantly gives you privacy from trackers and advertisements across the internet. 

### RustDesk Server 
[RustDesk](https://rustdesk.com/) is open source remote access software similar to TeamViewer or AnyDesk. It's free and open-source software that can easily be self-hosted, as I do via a Proxmox LXC. I've combined this with a wake-on-LAN bash script on the main server, allowing me to wake my PC from any place and then remote into it. This came in handy, reducing my overall power consumption on my laptop, as all the actual compute from me taking notes or running software could be done on my main PC. However, it had some drawbacks, one being a mismatch of display server, as my main PC has Cinnamon DE which doesn't work well with Wayland at the minute and therefore had to be X11, whereas my laptop has always been Wayland, causing some minor issues with things such as screen tearing.  

### Element Synapse
[Synapse](https://element.io/en) is an open source Matrix homeserver implementation made by Element, who I also used for the client. It's a decentralised messaging app similar to Discord or Slack but controlled completely by myself, allowing private communication between me and others. In recent times, however, I have been switching to [Fluxer](https://fluxer.app/) as it seems closer to Discord, which I'm used to, but I don't believe it to yet have good self-hosting support.  

### WatchYourLAN 
[WatchYourLAN](https://github.com/aceberg/WatchYourLAN) is a lightweight webgui-based network IP scanner. 

### Homelable
[Homelable](https://homelable.net/) is a self-hosted visual canvas for devices and software you use.

### VMs
One VM I have is [Nextcloud](https://nextcloud.com/); this VM also is Tailscaled. The best way to describe Nextcloud is as MS Office but privacy-focused and self-hosted; it offers features like video chatting, notes, photo storage, as a NAS, calendar, mail, and contacts. Overall, it's a very powerful piece of tech that I am amazed is FOSS (Free Open Source Software).

Another is [TrueNAS](https://www.truenas.com/), which unsurprisingly is Network Attached Storage. It also has a good UI design, provides RAID for its disks, and is a FOSS alternative to Unraid. If you really care about data storage, this is a good option.

Game servers are also on my homelab; gone are the days of asking others to start the server or paying for an undoubtedly good server, but with less customization. With this, you have full control over everything, from server software to mods, to domain. Everything. And it can run 24/7. Like with everything I've spoken about, there is a certain level of risk involved, especially port forwarding like you'd need for a Minecraft server, but it's quite minimal. Overall, I would suggest reading up on the risks before fully committing to this project.



![Diagram of the homelab's servers and services](photos/homelabdiagram.png)

## At what cost?
The best way I've found to start homelabbing is with old desktops on Facebook Marketplace. I bought 2 desktops for my homelab and combined them; this cost a total of £70: 1 HP Pavilion for £20, and a custom PC for £50. In hindsight, this was a bit over the top and I could have saved some money by buying perhaps a mini ThinkCentre. My homelab consists of 16GB of DDR3 at a reasonable 1600MHz, an Intel i5-3330 (4) @ 3.200GHz, and a GTX 760 (although getting GPU passthrough to work on Proxmox is a pain). Anyone who doesn't pay a flat fee for electricity should probably take that into account too. Most homelabs don't use more than a few pounds per day, but if that is an issue, you can look towards either ARM-based home servers, like Raspberry Pis, or a laptop server, which should lower wattage.

___

## Update 
Below will be my homelabbing journey with new ideas and new projects I will be trying!

I bought a mini PC which is significantly more powerful, which I use to run Minecraft and game servers that can handle more players.
I also have started a [homelab control pannel]() 

#### What is Wazuh? (2/10/2026)

Wazuh is an open-source security monitoring and threat detection platform. It can collect security-related data from computers and servers, analyse it, and report potential problems to a central dashboard.

I’m using Wazuh in my homelab as a centralised way of monitoring my Proxmox servers and other systems. Wazuh agents run on individual machines and send information back to a Wazuh manager, where it can be analysed.

Some of the things Wazuh can monitor include system logs, file integrity, running processes, configuration changes, vulnerabilities and suspicious activity. This makes it useful for both security monitoring and learning about SIEM and endpoint detection concepts.

For my setup, the goal is to have my Proxmox infrastructure continuously reporting security events to a central Wazuh instance rather than having to manually inspect each machine I used a proxmox ubuntu server VM for this.

![Wazuh Home Pannel](/photos/Wazuh.png)


#### Ignis
I've also set up [Ignis](https://github.com/Nystik-gh/ignis), which lets me run Obsidian through a web browser. I've deployed it as an LXC on Proxmox so I can access my Obsidian vault from pretty much anywhere without needing the desktop application. For security, I've put [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/) in front of it as well as Basic Authentication on the website, giving me two layers of authentication before anyone can access the vault. It's another nice example of how I can take software I'd normally run locally and turn it into a self-hosted service in my homelab.

### Finally bought a 3rd node
This means that I can use HA, I havent set that up as of yet. I bought this node because of how underpowered by first main PVE node is. Its an old computer which isnt prepared to handle all of the services I had on it. So I've moved them. This new node is another Dell optiplex 7080 with a  Intel Core i5-8500 CPU and 16Gb DDR4. Only around 120Gb of storage, but its not my main storage thankfully. 

![pve3 node](/photos/pve3.png)

#### My Metric Server
After HackSheffieldX I had [Grafana](https://grafana.com/) in the back of my mind. They were a sponsor of the event and it made me look more into the service. So I searched for a metric server and set it up for my homelab I used [InfluxDB](https://www.influxdata.com/) for storing and collecting data, and then a grafana pre-made dash for displaying this. (I added the docker image for grafana image rendering too) ![proxmox stats from grafana](/photos/Proxmox%20VE%20Cluster%20[Flux]-1796045595485.png)


___

As of recent, my housemates have all started homelabbing with much more powerful homelabs than me! 
___