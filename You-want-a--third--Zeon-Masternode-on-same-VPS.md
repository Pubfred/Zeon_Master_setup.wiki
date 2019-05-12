## Let's Go ...

You have already installed 2 Masternodes , right ? 


# 1 : Type this commands (one at a time )
      zeon-cli stop

      zeoncli2 stop 

      mv $HOME/.zeon  $HOME/.zeon3

      sudo  echo "alias zeoncli3='zeon-cli -datadir=$HOME/.zeon3'" >>  ~/.bash_aliases

      sudo  echo "alias zeond3='zeond -datadir=$HOME/.zeon3 -daemon'" >>  ~/.bash_aliases

      . ~/.bashrc

# 2 : Install the Third Masternode

      bash generate_ipv6_address.sh
           (On Ubuntu 16.04 an upgrade will be necessary and proposed )

# 3 : Type this commands 
      zeond2

      zeond3

      (crontab -l ; echo "@reboot sleep 30 && zeond -datadir=$HOME/.zeon3 -daemon") | sort - | uniq - | crontab - 

# Easy , right ? 

To monitor synced status and masternode activation

     bash nodemon.sh 10  3  (for third masternode ) 




