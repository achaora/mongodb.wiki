# Assessment of Distributed MongoDB Using Researchers Publication Data




This report outlines the work and outcome of a project on implementing a scalable distributed MongoDB for storing publication data for a set of researchers.
 
Performance comparisons for searches on the data are conducted to establish efficiencies that may be gained through either modifying the search algorithms used or the data model applied.
 
Search algorithm comparisons include results obtained when using MongoDB’s map-reduce functionality. An implementation of MongoDB in a sharded environment is employed in the assessment, and a comparison is made with an approach where vertical scaling is used. Graphs plotting the outcomes will show what thresholds, if any,  would indicate the favorability of one approach over another under given resource constraints and varied data-set sizes.
 
An investigation will then be conducted to determine if variations to the data models used with the data will result in any observable gains or losses in search efficiencies.
 
The plan is to run all experiments in the FutureSystems environment and plans are to use the Python programming language and matplotlib libraries for visualizations of the outcomes.










Deployment

The project was conducted on MongoDB configurations on the India OpenStack IaaS cloud in FutureSystems. All scripts and referenced sample configuration files can be found in the git repository here.

Set-Up 1:
The set-up of the first configuration environment is shown in Fig 1 below, and deployment instructions follow:


Install Cloudmesh on VM using the instructions found here: Quickstart for an Openstack VM 
Run script vm_standalone_builder.py to create a VM for housing the stand-alone MongoDB database
Install the latest stable version of MongoDB on the VM created by issuing the commands:
	
		$ sudo apt-get update
$ sudo apt-get install -y mongodb-org

Start the MongoDB server by issuing the command below:

		$ sudo service mongod start

Start the mongos server by issuing the command:
		$ mongo --host [name of the MongoDB server]
Set_Up 2:
The set up of the second configuration environment is shown in Fig 2 below:

Install Cloudmesh on VM using the instructions found here:  Quickstart for an Openstack VM . The server running Cloudmesh will serve as the mongos (router) server. Alternatively, reuse the router server set-up in 1 above as the mongos server to the distributed MongoDB cluster.
From the mongos, run the script vm_cluster_builder.py to create a 3 node cluster for hosting the sharded MongoDB.  
Install the latest stable version of MongoDB on the VMs created by issuing the commands:
	
		$ sudo apt-get update
$ sudo apt-get install -y mongodb-org

Generate a keyFile for use with server authentication within the cluster by running the openssl command: 

$ openssl rand -base64 741 > mongodb-keyfile

	The above will ensure that the keyFile created is long and random, and only contains characters
in base64 set, as is required by MongoDB for key files. Restrict permissions on the keyFile to
the MongoDB owner by issuing the command:

$ chmod 600 mongodb-keyfile 

Copy the file keyfile, mongodb-keyfile, to all servers in the set-up, including the mongos server. Create and place the keyfile in an obscure directory/path with permissions set to where it is readable by the MongoDB owner.

Update the sample yaml mongos.conf, configsvr.conf and mongod.conf files with the correct path to the mongodb-keyfile on each server (find lines with place-holding text for the kefile path).

Place the mongos.conf file in the /etc folder of the mongos server. Place the configsvr.conf file in an appropriate folder e.g. /srv/mongodb  on each of the servers with the MongoDB cluster ‘configsvr’ role. Place the mongod.conf file in the /etc folder of each of the servers with the shard/database role (see configuration diagram above). Ensure that the permissions on the conf files are restricted but set to where they can be read by the account under which the MongoDB services run. 
