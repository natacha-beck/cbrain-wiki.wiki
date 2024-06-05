# CBRAIN on Rocky Linux installation

These notes were taken during the installation of CBRAIN on Rocky Linux.

## Common Setup

Ruby and various pre-requesite (mysql, libsodium...) need to be installed on Portal host (a.k.a: phost) and on Bourreau host (a.k.a: bhost).

### As root

```bash
dnf install -y perl libffi-devel readline-devel ruby sqlite-devel libsodium libsodium-devel mysql mysql-devel
dnf group install -y "Development Tools"
```

### As standard user

#### Install openssl 1.1.1w

```bash
# Install openssl 1.1.1w
mkdir ~/.local

cd /tmp/
curl -o openssl-1.1.1w.tar.gz  https://ftp.openssl.org/source/old/1.1.1/openssl-1.1.1w.tar.gz
tar -xzvf openssl-1.1.1w.tar.gz

cd /tmp/openssl-1.1.1w
./config --prefix=/home/cbrain/.local/openssl-1.1w
make
make install

# Fix libaries path and ssl certifcate
cd ~/.local/openssl-1.1w/
ln -s lib lib64
ln -s libcrypto.so.1.1 libcrypto.so.10
ln -s libssl.so.1.1 libssl.so.10
cd ssl/
ln -s /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem cert.pem

# Export env
export LD_LIBRARY_PATH="/home/cbrain/.local/openssl-1.1w/lib"
export PATH="/home/cbrain/.local/openssl-1.1w/bin:${PATH}"
```

#### Install rvm

```bash
gpg2 --keyserver hkp://keyserver.ubuntu.com --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
\curl -sSL https://get.rvm.io | bash -s stable
echo 'source $HOME/.rvm/scripts/rvm' >> ~/.bash_profile
source ~/.bash_profile
```

#### Install ruby

```bash
rvm install 2.7 --with-openssl-dir=$HOME/.local/openssl-1.1w
rvm install 2.7-head --with-openssl-dir=$HOME/.local/openssl-1.1w
rvm use 2.7-head --default
```

Then, follow the instruction to [install CBRAIN itself](https://github.com/aces/cbrain/wiki/Common-Setup#iii-cbrain-code-base) on BrainPortal and Bourreau, and [install the plugins](https://github.com/aces/cbrain/wiki/Common-Setup#v-plugins-installation).

### BrainPortal Setup

To configure the Database, please follow [this instruction](https://github.com/aces/cbrain/wiki/Common-Setup#iii-mysql-or-mariadb).
Then, follow the instruction to [setup the BrainPortal](https://github.com/aces/cbrain/wiki/BrainPortal-Setup).


### Bourreau Setup

For the Bourreau installation please refer to [Bourreau Setup](https://github.com/aces/cbrain/wiki/Bourreau-Setup).

