# Suricata Installation
## Ubuntu install dependencies
* sudo apt-get install libpcre3 libpcre3-dbg libpcre3-dev build-essential libpcap-dev libnet1-dev libyaml-0-2 libyaml-dev pkg-config zlib1g zlib1g-dev libcap-ng-dev libcap-ng0 make libmagic-dev libjansson-dev libnss3-dev libgeoip-dev liblua5.1-dev libhiredis-dev libevent-dev

## Suricata Installation
* sudo add-apt-repository ppa:oisf/suricata-stable
* sudo apt-get update
* sudo apt-get install suricata

# ELK Installation
## Install JAVA
* sudo apt-get install software-properties-common
* sudo add-apt-repository ppa:webupd8team/java 
* sudo apt-get update 
* sudo apt-get install oracle-java8-installer
在/etc/profile檔案加上環境變數

* export JAVA_HOME=/usr/lib/jvm/java-8-oracle 
* export JRE_HOME=/usr/lib/jvm/java-8-oracle/jre
* sudo apt-get install oracle-java8-set-default 
