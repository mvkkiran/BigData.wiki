# Welcome to the BigData

OK.
So what made me to write this here in GitHub, coz I found a a lot of material about installation of single node Hadoop cluster and guess what! most of them won't work (at least for me).

So I decided I will help people who are struggling like me to install a simple single node cluster.

So without any further delay and boring stuff I will directly jump into the installation instructions and also the possible errors that you might encounter during installation.

## Prerequisites
VIRTUAL BOX: it is used for installing the operating system on it.
OPERATING SYSTEM: You can install Hadoop on Linux based operating systems. Ubuntu and CentOS are very commonly used. In this doc, I am using Ubuntu.    
JAVA: You need to install the Java 8 package on your system.
HADOOP: You require Hadoop 2.10.0 package.

## Hadoop Installation

**Step 1:** [Click here](https://drive.google.com/file/d/0BwIBPXSoIx_FTk1RN2IzMU9zMm8/view) to install Java 8

**Step 2:**Extract the downloaded tar file to the home directory. So your Ubuntu home directory should have jdk1.8.0_101. If not please copy the jdk folder to your home folder in ubuntu.

**Step 3:** Download Hadoop 2.10.0 binary distribution from [here](https://www.apache.org/dyn/closer.cgi/hadoop/common/hadoop-2.10.0/hadoop-2.10.0.tar.gz) 

**Step 4:** Extract the downloaded hadoop distribution to home folder in ubuntu. So, your home folder should have Hadoop-2.10.0 folder in it.

**Step 5:** Go to terminal in ubuntu and open .bashrc file to Add the Hadoop and Java paths in the bash file (.bashrc).
command: `gedit .bashrc`

**Step 6:** Add the following lines to the end of .bashrc file

`#Adding Java to the PATH`

`export JAVA_HOME=/home/kiran/jdk1.8.0_101`

`export PATH=/home/kiran/jdk1.8.0_101/bin:$PATH`

`#Adding Hadoop to the PATH`

`export HADOOP_HOME=$HOME/hadoop-2.10.0`

`export HADOOP_CONF_DIR=$HOME/hadoop-2.10.0/etc/hadoop`

`export HADOOP_MAPRED_HOME=$HOME/hadoop-2.10.0`

`export HADOOP_COMMON_HOME=$HOME/hadoop-2.10.0`

`export HADOOP_HDFS_HOME=$HOME/hadoop-2.10.0`

`export YARN=$HOME/hadoop-2.10.0`

`export PATH=$PATH:$HOME/hadoop-2.10.0/bin`

Then save the file and close it.

**Step 7:** For applying all these changes to the current Terminal, execute the source command.
Command: `source .bashrc`

**Step 8:** To make sure that Java and Hadoop have been properly installed and configured on your system do the following:

Command: `java -version` (if this command throws error second command will also throw error)

Command: `Hadoop version`

_**If executing first command throws an error like "bash: no such file or directory java"**_
_**This is because there are some 32-bit libraries missing in your Ubuntu 64-bit. **_

Run: `apt-get install libc6-i386`

If apt-get was not able to locate the libc-i386 package you may need to --add-architecture and run apt-get update.

So do the following:

`sudo dpkg --add-architecture i386`

`sudo apt-get update`

`sudo apt-get install libc6-i386`

The above steps should fix the error and Command: `java -version` should display the current version of java which is jdk1.8.0_101.

***


## Edit the Hadoop Configuration files

Command: `cd hadoop-2.7.3/etc/hadoop/`

Command: `ls` (will display all the configuration files of Hadoop)

**Step 1:** Open core-site.xml and edit the property mentioned below inside configuration tag:

`<configuration>`

`<property>`

`<name>fs.default.name</name>`

`<value>hdfs://localhost:9000</value>`

`</property>`

`</configuration>`

Save and close the file.

**Step 2:** Edit hdfs-site.xml and edit the property mentioned below inside configuration tag:

`<configuration>`

`<property>`

`<name>dfs.replication</name>`

`<value>1</value>`

`</property>`

`<property>`

`<name>dfs.permission</name>`

`<value>false</value>`

`</property>`

`</configuration>`

**Step 3: **Edit the mapred-site.xml file and edit the property mentioned below inside configuration tag:
In some cases, mapred-site.xml file is not available. So, we have to create the mapred-site.xml file using mapred-site.xml template.

Command: `cp mapred-site.xml.template mapred-site.xml`

Command: `gedit mapred-site.xml`

Copy the below lines:

<configuration>

<property>

<name>mapreduce.framework.name</name>

<value>yarn</value>

</property>

</configuration>

**Step 4:** Edit yarn-site.xml and edit the property mentioned below inside configuration tag:

`<configuration>`

`<property>`

`<name>yarn.nodemanager.aux-services</name>`

`<value>mapreduce_shuffle</value>`

`</property>`

`<property>`

`<name>yarn.nodemanager.auxservices.mapreduce.shuffle.class</name>`

`<value>org.apache.hadoop.mapred.ShuffleHandler</value>`

`</property>`

`</configuration>`

**Step 5:** Edit hadoop-env.sh and add the Java Path as mentioned below:

Command: `vi hadoop–env.sh`

paste the below line:

`export JAVA_HOME=/home/kiran/jdk1.8.0_101`

**Step 6:** Go to Hadoop home directory and format the NameNode. To do this, first go to home directory in ubuntu and do the following:

Command: `cd hadoop-2.10.0`

Command: `bin/hadoop namenode -format`

This formats the HDFS via NameNode. This command is only executed for the first time. Formatting the file system means initializing the directory.

Never format, when you are running Hadoop filesystem. You will lose all your data stored in the HDFS. 

**Step 7:** Once the NameNode is formatted, go to `hadoop-2.10.0/sbin` directory and start all the daemons. 

Command: `./start-all.sh`

**_If the above command throws an error like : "libhadoop.so.1.0.0 which might have_**
**_disabled stack guard. The VM will try to fix the stack guard now. It's_**
**_highly recommended that you fix the library with 'execstack -c_**
**_<libfile>', or link it with '-z noexecstack'."_**

Stop JVM from printing the stack guard warning to stdout/stderr, because this is what breaks the HDFS starting script.

Do it by replacing in your `etc/hadoop/hadoop-env.sh line:`

`export HADOOP_OPTS="$HADOOP_OPTS -Djava.net.preferIPv4Stack=true"`

with

`export HADOOP_OPTS="$HADOOP_OPTS -XX:-PrintWarnings -Djava.net.preferIPv4Stack=true"`

Once you do the above changes fire all the services using:

Command: `./start-all.sh`

else you can start the processes one by one: (I prefer this so that you clearly know which one will throw errors or warnings)

Command: `./hadoop-daemon.sh start namenode`

Command: `./hadoop-daemon.sh start datanode`

Command: `./yarn-daemon.sh start resourcemanager`

Command: `./yarn-daemon.sh start nodemanager`

Command: `./mr-jobhistory-daemon.sh start historyserver`

_**(while running the above commands if any of them throw some warnings just ignore them as they are not going to stop any of the processes from running)**_

**If you are getting any localhost ssh port connection refused kind of errors do the following things:**

`sudo apt-get remove openssh-client openssh-server`

and then reinstall

`sudo apt-get install openssh-client openssh-server`

and also change the core-site.xml file contents:

`<value>hdfs://localhost:9000</value>`

to

`<value>hdfs://0.0.0.0:9000</value>`

After spinning all the services successfully
To check that all the Hadoop services are up and running, run the below command.

Command: `jps`

**Final Step:** Now open the browser and go to localhost:50070/dfshealth.html to check the NameNode interface. If the page is displayed with the Hadoop Overview Localhost:9000 (Active), congrats...! you have successfully setup a single node Hadoop cluster on your system...

Now get your hands dirty with some map-reduce programs...
***

