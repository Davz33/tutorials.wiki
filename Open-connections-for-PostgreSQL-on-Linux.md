### Open the desired port (default for postgres is TCP 5432)  
for firewall-d based systems via:  
`firewall-cmd --zone=public --add-port=5432/tcp --permanent`  
`firewall-cmd --reload`  
for ufw based systems via:  
`ufw allow 5432`  
for all other cases:  
`iptables -A INPUT -p tcp --dport 5432 -j ACCEPT` followed by   
`service iptables restart` or, for systemctl based systems, `systemctl restart iptables`


### Check that postgres is listening and which port is it listening on (default is TCP 5432)  
`netstat -tulpn | grep LISTEN`  

if postgres shows only `127.0.0.1`, it means only localhost connections are allowed  

look for the location of your postgres config file named postgres.conf  
`-u postgres psql -c 'SHOW config_file'`  

### edit postgres.conf:    
`listen_addresses = 0.0.0.0`  
`port = 5432`  
 
### edit pg_hba.conf
it is located in the same directory as postgres.conf  
Add `host  all  all  0.0.0.0/0  md5` and `host  all  all  ::/0  md5` at the end of the file  

### restart postgres  
`systemctl restart postgresql.service`