# Discourse findings

Installed discourse on a remote VM via docker.

Followed their official doc: https://github.com/discourse/discourse/blob/main/docs/INSTALL-cloud.md

Requirements for this path:

- TLD that is accessible via the internet and has ports 443/80 open for letsencrypt
- a remote VM
- a functioning outbout mail server
- a functioning receiving email address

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

Now open browser and point to the installation domain.
You will now be able to create your first admin user with the configured e-mail.
Impact: as it is public, an attacker will see what your admin e-mail address is. They can also try and make an account and thus spam your inbox.

In case of things not working:

```
sudo -s
cd /var/discourse
./discourse-doctor
```