Uncomplicated Firewall (UFW)<br/>

your existing rules<br/>

sudo ufw allow 30333 comment 'Node port' <br/>
sudo ufw allow 30433 comment 'Node DSN port'<br/>
sudo ufw allow 30533 comment 'Farmer port'