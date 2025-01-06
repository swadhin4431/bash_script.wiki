~~~
[root@jenkins-host-mon-all-present-services net]# lspci -v | grep -i ether -A 14 | grep -i capa | cut -d ':' -f 2 | cut -d ']' -f 2 | tr -d ' ' | grep -i dev | tr '-' ':' 
DeviceSerialNumber01:00:00:00:68:4c:e0:00
~~~

~~~
[root@jenkins-host-mon-all-present-services net]# lspci -v | grep -i ether -A 14 | grep -i capa | cut -d ':' -f 2 | cut -d ']' -f 2 | tr -d ' ' | grep -i dev | tr '-' ':' | awk -F'01' '{print $1}'
DeviceSerialNumber
~~~

~~~
[root@jenkins-host-mon-all-present-services net]# lspci -v | grep -i ether -A 14 | grep -i capa | cut -d ':' -f 2 | cut -d ']' -f 2 | tr -d ' ' | grep -i dev | tr '-' ':' | awk -F'01' '{print $2}'
00:00:00:68:4c:e0:00
~~~