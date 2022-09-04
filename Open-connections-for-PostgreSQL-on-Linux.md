If not already open, open the desired port (default for postgres is TCP 5432) through the firewall setting via:   
`firewall-cmd --zone=public --add-port=5432/tcp --permanent`  
`firewall-cmd --reload`  

Check that postgres is listening and which port is it listening on (default is TCP 5432)  
`sudo netstat -tulpn | grep LISTEN`  

if postgres shows only `127.0.0.1`, it means only localhost connections are allowed  

look for the location of your postgres config file named postgres.conf  
`sudo -u postgres psql -c 'SHOW config_file`  

edit postgres.conf:    
`listen_addresses = 0.0.0.0`  
`port = 5432`  
 
edit pg_hba.conf, which is located in the same directory as postgres.conf, by adding  
`host  all  all  0.0.0.0/0  md5`  
`host  all  all  ::/0  md5` 
at the end of the file  

finally, restart postgres  
`systemctl restart postgresql.service`