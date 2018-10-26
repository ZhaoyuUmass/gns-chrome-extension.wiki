# Bringing up total system

## Steps :

Prerequisites: Java 8, ant, mongodb

This steps expects the user to launch gns server, managed dns portal to be be in same vpc.

1.Setting up GNS as managed DNS service on amazon ec2 using 3 nodes.

``````
git clone https://github.com/ramtejatadishetti/GNS.git
cd GNS
ant
``````
For every ec2 instance, follow the steps mentioned:

a) Open the configuration file located in conf/gnsserver.1local.properties. Replace ip address of active.GNSApp1 with your local ip address.
``````
active.GNSApp1=127.0.0.1:24403

reconfigurator.reconfigurator1=127.0.0.1:2178
``````

b) Change the value of DNS_SERVER_NODES to corresponding GNSApp. The value of DNS_SERVER_NODES should be GNSApp1 
``````
DNS_SERVER_NODES=GNSApp1
IS_MANAGED_DNS=true
`````` 


c) Starting GNS which also provides Managed DNS as service
``````
 sudo bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1local.properties restart GNSApp1 reconfigurator1
``````


2. Start Name Certification Service Portal by following the steps:
Prerequisites: `python3`, `oscrypto`, `certbuilder`, `flask` , `mysql`

Get the latest version of source using git.

``````
git clone https://github.com/ZhaoyuUmass/ncsportal.git

cd ncsportal

``````

Create certificate for root_ca, directories for string certificates, private keys:

``````
python certs.py

./startup_script.sh

``````

Build schema using mysql:

Login into mysql server using cmdline.

Create a database with name ncs.

Create a table with name name_data with following fields.

``````

CREATE TABLE name_data(
    user_id BIGINT NOT NULL AUTO_INCREMENT,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(50),
    mobile VARCHAR(15),
    address vARCHAR(150),
    identifier VARCHAR(64) NOT NULL,
    gns_provider VARCHAR(130) NOT NULL,
    certificate_file_name VARCHAR(150) NOT NULL,
    verified TINYINT,
    time_stamp TIMESTAMP,
    PRIMARY KEY ( user_id ),
    UNIQUE KEY (identifier)
);
``````

Update mysql username, password, port by changing MYSQL_DATABASE_USER, MYSQL_DATABASE_PASSWORD, MYSQL_DATABASE_PORT in final_app.py

Starting the server:

``````
sudo python final_app.py
``````

Open your browser and register your first name.


3. Get the root ca certificate created at NCS portal and add it to trust store of each of GNS instance using 
Each certificate is added to truststore by giving an unique name, alias. After which any operation on the certificates is done by using this alias.
 
Add the trusted ca using the key tool.

`keytool -import -trustcacerts -file <path_to_ca_certficate> -alias <alias_name> -keystore conf/trustStore.jks`

You will be prompted for keystore password and confirmation to add the certificate into truststore.

## Steps for deleting a trusted CA from a certificate trust store :

`keytool -delete -alias <alias_name> -keystore conf/trustStore.jks`

4. Start Managed DNS portal by following steps in [Manged-DNS-portal-wiki](https://github.com/ramtejatadishetti/persistent-gns-client/wiki)


5. Register names for gns, ncs, default, gpserver using ncs portal by navigating to portal using its ipaddress.

6. Update A-records for above names by accessing managed dns portal by navigating to portal using its ipaddress.
 
`````
gns.opengns.com = < IP of managed dns portal >
ncs.opengns.com = <IP of NCS portal>
default.opengns.com = <IP of default landing page>
gpserver.opengns.com = <IP of one of instances of GNS server>

`````

7. Get the browser extension for chrome from [chrome-webstore](https://chrome.google.com/webstore/detail/gns/folhanjnoflppobdabppgfpcollalpbe) 

The source code is at here: [gns-chrome-extension](https://github.com/ZhaoyuUmass/gns-chrome-extension/)
