sudo apt-get update -y

sudo apt-get install -y libevent-2.1-6

sudo apt-get install -y libevent-pthreads-2.1-6


echo "deb http://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/Debian_9.0/ ./" >> /etc/apt/sources.list

wget https://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/Debian_9.0/Release.key -O- | sudo apt-key add

sudo apt-get install libzmq3-dev

wget https://github.com/kawkawcoin/kawkawcore/releases/download/v1.0.0.1/ubuntu-20.zip

unzip ubuntu-20.zip

mkdir -p ~/.kawkaw/

touch ~/.kawkaw/kawkaw.conf

echo "rpcuser=users1" > ~/.kawkaw/kawkaw.conf

echo "rpcpassword=passs1" >> ~/.kawkaw/kawkaw.conf

echo "prune=550" >> ~/.kawkaw/kawkaw.conf

echo "daemon=2" >> ~/.kawkaw/kawkaw.conf

chmod +x kawkawd 

chmod +x kawkaw-cli

./kawkawd -daemon

./kawkaw-cli getnewaddress