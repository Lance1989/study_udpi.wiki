# 1. preset 5-tuple for testing
* we can do this by dpi flow add|del src-ip <ip-addr> dst-ip <ip-addr> src-port <port> dst-port <port> protocol <protocol> vrf-id <nn>
* so we can test the specify flow quickly
* or we don't preset 5-tuple. we can wait the uDPI plugin to analysis and then set the 5-tuple itself

# 2. hyperscan preset rule

* rule written in dpi.c, contained in variable app_match_rules[]
* these rules are exacted from https://rules.emergingthreats.net/open-nogpl/snort-2.9.0/emerging-all.rules
* so this preset rules will become our default hyperscan database

# 3. set interface promiscuous
* we can do this by vppctl cmd
```
set int promiscuous on|off <interface-name> # uDPI need this feature on, so we can get all the traffic from nic
``