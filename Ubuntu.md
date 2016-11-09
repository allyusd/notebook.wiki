## Ubuntu

### install Qt5

```
sudo add-apt-repository -y ppa:beineri/opt-qt57-trusty
sudo apt-get update
sudo apt-get install -y qt-latest

. "/opt/qt57/bin/qt57-env.sh"
```

### install latest gcc (NOT TEST)

```
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install -y gcc-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 60 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```

[How can i Update gcc 5.3 to 6.1?](http://askubuntu.com/questions/781972/how-can-i-update-gcc-5-3-to-6-1/781977)
