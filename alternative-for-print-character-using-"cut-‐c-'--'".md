
~~~~ 
[root@jenkins-host-mon-all-present-services net]# lspci -v | grep -i ether -A 14 | grep -i capa | cut -d ':' -f 2 | cut -d ']' -f 2 | tr -d ' ' | grep -i dev | tr '-' ':' | cut -c -19
DeviceSerialNumber0
[root@jenkins-host-mon-all-present-services net]# lspci -v | grep -i ether -A 14 | grep -i capa | cut -d ':' -f 2 | cut -d ']' -f 2 | tr -d ' ' | grep -i dev | tr '-' ':' | cut -c 19-
01:00:00:00:68:4c:e0:00
~~~~