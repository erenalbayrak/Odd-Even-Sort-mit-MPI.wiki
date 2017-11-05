1.	http://mpitutorial.com/tutorials/launching-an-amazon-ec2-mpi-cluster/ 
2.	kate ~/.starcluster/config &
3.	CLUSTER_SIZE = …
4.	starcluster start mpicluster
5.	starcluster sshmaster mpicluster
6.	(on server) Inhalt von  /etc/hosts in datei wie “host_file” schreiben
7.	starcluster put mpicluster OddEven_V2.c /home/sgeadminstar
8.	mpicc OddEven_V2.c -o OddEven_V2
9.	mpirun ./OddEven_V2 -n 4 -f host_file
10.	starcluster terminate mpicluster