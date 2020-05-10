
####  1 - Create a new free tier instance on EC2 (if you don't know how check my other guides)
- Security policy:
  - allow all tcp traffic 
  - origin -> your ip
####  2 - [Install docker](https://github.com/SuperMarioOfficial/Docker-Wiki/wiki/Install-docker-Ubuntu)
####  3 - Lunch this script
```
curl -sSL https://websploit.org/install.sh | sudo bash
```
####  4 - docker kill $(sudo docker ps -q) 
####  5 - docker -d -P <name of the container>
####  6 - docker ps -> copy the port
####  7 - go to your browsers and copy paste the 'Public DNS (IPv4):port'
