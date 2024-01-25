# Discourse findings

Installed discourse on a remote VM via docker.

Followed their official doc: https://github.com/discourse/discourse/blob/main/docs/INSTALL-cloud.md

tl;dr
```
sudo apt install docker.io
sudo apt install git
sudo -s
git clone https://github.com/discourse/discourse_docker.git /var/discourse
cd /var/discourse
chmod 700 containers
./discourse-setup
----8<-----
Hostname for your Discourse? [discourse.example.com]: 
Email address for admin account(s)? [me@example.com,you@example.com]: 
SMTP server address? [smtp.example.com]: 
SMTP port? [587]: 
SMTP user name? [user@example.com]: 
SMTP password? [pa$$word]: 
Let's Encrypt account email? (ENTER to skip) [me@example.com]: 
Optional Maxmind License key () [xxxxxxxxxxxxxxxx]:
----8<-----
```

In case of things not working:

```
sudo -s
cd /var/discourse
./discourse-doctor
```