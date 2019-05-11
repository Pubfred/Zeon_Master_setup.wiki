## No problem !!!

First choose a VPS provider with IPV6 like Vultr 

<a href="https://www.vultr.com/?ref=7568725"><img src="https://github.com/Pubfred/Zeon_Master_setup/blob/master/img/vultr_35.png"></a>

Do not forget to enable IPV6

<a href="https://www.vultr.com/?ref=7568725"><img src="https://github.com/Pubfred/Zeon_Master_setup/blob/master/img/Enable_ipv6.png"></a>

git clone https://github.com/Pubfred/Zeon_Master_setup.git

cd Zeon_Master_setup


# 1 : Install one Masternode
First Install one Masternode Ipv4 or IPv6 : 

    bash Zeon_Master_setup_ipv4.sh

# 2 : Type this commands (one at a time )

zeon-cli stop

mv $HOME/.zeon  $HOME/.zeon2

sudo  echo "zeon-cli2='zeon-cli -datadir=~/.zeon2'" >>  ~/.bash_aliases

sudo  echo "zeond2='zeond -datadir=~/.zeon2 -daemon'" >>  ~/.bash_aliases

. ~/.bash_aliases

      (do not forget the dot  . ~/.bash_aliases )
     
# 2 : Install the second Masternode
    bash Zeon_Master_setup_ipv6.sh

# 3 : Type this commands 
zeond2

# Easy , right ? 

To monitor synced status and masternode activation
 
bash nodemon.sh 10   (for first masternode )

bash nodemon.sh 10  2  (for second masternode ) 

 



















