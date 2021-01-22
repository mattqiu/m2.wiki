 brew tap AdoptOpenJDK/openjdk
  brew install --cask adoptopenjdk8 
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.10.2-darwin-x86_64.tar.gz
 1239  wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.10.2-darwin-x86_64.tar.gz.sha512
 1240  shasum -a 512 -c elasticsearch-7.10.2-darwin-x86_64.tar.gz.sha512
 1241  tar -zxf elasticsearch-7.10.2-darwin-x86_64.tar.gz
 1242  cd elasticsearch-7.10.2
./bin/elasticsearch

覆盖app/etc/di.xml

UPDATE `magento2`.`core_config_data` SET `value` = 'elasticsearch7' WHERE `config_id` = 114




