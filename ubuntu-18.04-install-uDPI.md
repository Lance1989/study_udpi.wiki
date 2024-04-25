Welcome to the study_udpi wiki!
Here are some troubleshot that maybe useful!

# 1 failed at make install-dep
## 1.1 bash stop at script.deb.sh
- modify Makefile: curl -s https://packagecloud.io/install/repositories/fdio/2001/script.deb.sh --> curl -s https://packagecloud.io/install/repositories/fdio/master/script.deb.sh
- old resource is gone!

## 1.2 unable to get vpp/vpp-dev
- apt-get -y --force-yes install vpp vpp-dev
- ubuntu 18.04 has no vpp/vpp-dev
- use source code to compile vpp or vpp-debug
    - git clone https://gerrit.fd.io/r/vpp
    - change to vpp 20.01
    - build vpp(debug) from source code
    - make install-dep & make install-ext-deps & make build & make pkg-deb
    - install vpp(debug) and run vpp
    - dpkg -i build-root/*.deb
    - uninstall vpp(debug)
    - dpkg -r vpp-dev vpp-dbg vpp-ext-deps vpp-plugin-core vpp-plugin-dpdk vpp-api-python python3-vpp-api libvppinfra libvppinfra-dev
    - dpkg --purge vpp

# 2 failed at make build-install-package-hyperscan
## 2.1 failed at git apply $(BR)/../0001-build-package-for-hyperscan.patch
- uDPI depend on hyperscan v5.3.0
- newest hyperscan, v5.4.2 is so different
- the patch can't be applied to v5.4.2,bu works on v5.3.0
- so change hyperscan from master to v5.3.0

# 3 failed at make build-package
## 3.1 failed at Packager.cmake' line 51/52/65
- because this fork from liu, excute the cmd "git describe" and get nothing
- so we need to set the $VER as v20.05-rc0-7-gd37b9f1

