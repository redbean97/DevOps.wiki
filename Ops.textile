1. download file:
- curl -o mvm-cso-rocky-22-06-20.qcow2 http://artifactory.k15.sprc.samsung.pl/artifactory/cso-mvm/base/rocky/mvm-cso-rocky-22-06-20.qcow2
2. push file lên jfrog
- curl -u admin:password -T test.txt "http://165.213.78.62:8084/artifactory/"
3. set NAT

> iptables -t nat -A POSTROUTING -o eno4 -j MASQUERADE
> iptables -A INPUT -i br-int -j ACCEPT
> iptables -A INPUT -i eno4 -m state --state ESTABLISHED,RELATED -j ACCEPT
> iptables -A OUTPUT -j ACCEPT

