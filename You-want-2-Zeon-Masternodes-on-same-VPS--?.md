## No problem !!!

# 1 : Install one Masternode
First Install one Masternode Ipv4 or IPv6 : 
 

# 2 : Type this commands (one at a time )

zeon-cli stop 
mv ~/.zeon  ~/.zeon2
sudo  echo "zeon-cli2='zeon-cli -datadir=~/.zeon2'" >>  ~/.bash_aliases
sudo  echo "zeond2='zeond -datadir=~/.zeon2 -daemon'" >>  ~/.bash_aliases
. ~/.bash_aliases

# 2 : Install the second Masternode


# 3 : Type this commands (one at a time )
zeond2

Easy , right ? 












