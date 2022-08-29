This will guide you to setup a node on ubuntu vps

install all dependencies needed

sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3

 sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev

 sudo apt-get install libboost-all-dev

sudo apt-get install software-properties-common

sudo add-apt-repository ppa:bitcoin/bitcoin

sudo apt-get update

sudo apt-get install libdb4.8-dev libdb4.8++-dev

sudo apt-get install libminiupnpc-dev

sudo apt-get install libzmq5-dev

download daemon from repository

wget https://github.com/kawkawcoin/kawkawcore/releases/download/v1.0.0.1/daemon.zip

unzip daemon.zip -d /usr/bin

cd /usr/bin

chmod +x kawkawd

chmod +x kawkaw-cli

cd

mkdir .kawkaw

create file kawkaw.conf

cd .kawkaw

cat > kawkaw.conf

nano kawkaw.conf

rpcuser=xxxx

rpcpassword=xxxxx

daemon=1

save and close 

now digit

cd

kawkawd -daemon             to start the daemon

kawkaw-cli getinfo     and so on



