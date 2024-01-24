iRedMail supports openldap [as backend](https://docs.iredmail.org/iredmail-easy.getting.start.html#choose-preferred-backend)
However KeyCloak cannot run its own openldap server (it can integrate with an external ldap server though)

 
iRedMail looks to be an accumulation of a number of other tools. So the complexity to integrate with KeyCloak is very high: (in bold those requiring authentication)
- backend -  configuration of DB (openldap / mysql/mariadb / postgres)
- **postfix** - mailserver -> needs to know users  
- **dovecot** - imap server -> authentication
- **mlmmj** -  simple mailinglist manager -> potential need to manage lists.
- amavisd -  antispam
- iredapd -  postix policy server 
- clamav -  antivirus
- spamassassin -  antispam
- **roundcubemail** -  webmail -> authentication needed
- **sogo** -  groupware / calendar / addrbook -> 
- fail2ban - security 
- **iredadmin** - manage accounts  
- netdata - monitoring
- optional_components -  
- cleanup -

A potential way ahead would be to set up an openldap server, that is provisioned by KeyCloak, and then integrate iRedmail to this openldap.
