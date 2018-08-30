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
* sudo apt-get install oracle-java8-installer <br />
在/etc/profile檔案加上環境變數
* export JAVA_HOME=/usr/lib/jvm/java-8-oracle 
* export JRE_HOME=/usr/lib/jvm/java-8-oracle/jre
* sudo apt-get install oracle-java8-set-default 

## Elasticsearch Installation
* wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
* sudo apt-get install apt-transport-https
* echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
* sudo apt-get update && sudo apt-get install elasticsearch
* sudo /bin/systemctl daemon-reload
* sudo /bin/systemctl enable elasticsearch.service
* sudo systemctl start elasticsearch.service 

## Kibana Installation
* sudo apt-get update && sudo apt-get install kibana
* sudo /bin/systemctl daemon-reload
* sudo /bin/systemctl enable kibana.service
* sudo systemctl start kibana.service

## Logstash Installation
* sudo apt-get update && sudo apt-get install logstash <br />
Test Command: <br />
* sudo /usr/share/logstash/bin/logstash -e 'input {stdin{}} output{ stdout{}}' --path.settings /etc/logstash