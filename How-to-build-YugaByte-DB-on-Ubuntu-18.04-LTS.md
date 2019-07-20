```
sudo apt install -y build-essential python-pip cmake unzip autoconf libtool pkg-config libssl-dev libicu-dev bison flex uuid-dev libbz2-dev libreadline-dev maven
git clone https://github.com/YugaByte/yugabyte-db
cd yugabyte-db
git checkout v1.3.0
./yb_build.sh
```