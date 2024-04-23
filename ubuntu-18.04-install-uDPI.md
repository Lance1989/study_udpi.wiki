Welcome to the study_udpi wiki!

# 1 failed at make install-dep
## 1.1 bash stop at script.deb.sh
- modify Makefile: curl -s https://packagecloud.io/install/repositories/fdio/2001/script.deb.sh --> curl -s https://packagecloud.io/install/repositories/fdio/master/script.deb.sh
- old resource is gone!

## 1.2 unable to get vpp/vpp-dev
- apt-get -y --force-yes install vpp vpp-dev
- ubuntu 18.04 has no vpp/vpp-dev
- use source code to compile vpp or vpp-debug
