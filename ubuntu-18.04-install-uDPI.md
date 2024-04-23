Welcome to the study_udpi wiki!

# 1 make install-dep failed

- modify Makefile: curl -s https://packagecloud.io/install/repositories/fdio/2001/script.deb.sh --> curl -s https://packagecloud.io/install/repositories/fdio/master/script.deb.sh
- old resource is gone!

- apt-get -y --force-yes install vpp vpp-dev
- ubuntu 18.04 has no vpp/vpp-dev
- use source code to compile vpp or vpp-debug
