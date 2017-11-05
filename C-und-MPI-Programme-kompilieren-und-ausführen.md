Normales C-Programm kompilieren: 
> gcc name.c -o name

MPI-Programm kompilieren:        
> mpicc OddEven_V2.c -o OddEven_V2

Ausführen C-Programm:   
> ./name

Ausführen MPI-Programm: 
> mpirun ./OddEven_V2 -n 4 -f host_file

"host_file" ist eine Datei, in der alle IP Adressen des Clusters gespeichert sein müssen.
Wird das Programm lokal ohne Cluster aufgerufen, wird der Parameter "-f" und "host_file" weggelassen.