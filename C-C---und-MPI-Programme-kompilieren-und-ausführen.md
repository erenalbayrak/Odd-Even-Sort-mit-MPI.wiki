Normales C-Programm kompilieren: 
> gcc name.c

C++-Programm kompilieren:
> g++ code.cpp

MPI-Programm kompilieren im C-Code:        
> mpicc code.c

MPI-Programm kompilieren im C++-Code
> mpic++ code.cpp

Ausführen C/C++-Programm:   
> ./a.out

Ausführen MPI-Programm: 
> mpirun -n 4 -f host_file ./a.out

"host_file" ist eine Datei, in der alle IP Adressen des Clusters gespeichert sein müssen.
Wird das Programm lokal ohne Cluster aufgerufen, wird der Parameter "-f" und "host_file" weggelassen.