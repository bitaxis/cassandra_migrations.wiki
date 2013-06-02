# Instalation

1. Download Cassandra from [http://cassandra.apache.org/download/](http://cassandra.apache.org/download/)

2. Untar the package, put it in /opt/bin and setup other directories:  
> tar -zxvf apache-cassandra-1.2.1-bin.tar.gz`  
> sudo mv apache-cassandra-1.2.1 /opt/cassandra`  
> sudo mkdir -p /var/log/cassandra`  
> sudo chown -R \`whoami\` /var/log/cassandra`  
> sudo mkdir -p /var/lib/cassandra`  
> sudo chown -R \`whoami\` /var/lib/cassandra`  

3. Add Cassandra binaries to path by adding the following line to ~/.profile  
`export PATH=$PATH:/opt/cassandra/bin`

4. Run the following line to add the binaries to path without logging in again  
`source ~/.profile`

5. Try to run it with:  
`cassandra -f\´

If it does not work, try installing JDK version 7:  
`sudo apt-get install openjdk-7-jre-headless openjdk-7-jre-lib`  
`sudo update-alternatives --config java`  

Pick the newes java available and try again:  
`cassandra -f`

You're all set to play with Cassandra in development environment!