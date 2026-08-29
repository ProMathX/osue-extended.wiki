# Welcome to the OSUE wiki!
# Achtung: Dieses Wiki ist aus 2019 Ergänzungen sind markiert

Betriebssysteme war laut dem alten Curriculum (vor 2023) ein Pflichtfach

* [2019](https://curricula.fsinf.at/data/pdf/033-534-2019-06-27-curriculum.pdf) Auf der Seite 6
* [2022](https://curricula.fsinf.at/data/pdf/033-534-2022-06-29-curriculum.pdf) Auf der Seite 6

Aufgrund der niedrigen LVA-Anmeldungen ab 2023, geht dieses Fach etwas an Popularität etwas runter, der Schwierigkeitsgrad wurde "gesenkt"-> es gibt seit 2023 immer die gleichen [Tests](https://vowi.fsinf.at/wiki/TU_Wien:Betriebssysteme_VU_(Puschner))

>Bzgl. Theorietest: 1. Beispiel ist immer Semaphoren, 2. Beispiel ist im Regelfall entweder Scheduling (RR, HRRN, ...), Page Replacement (Clock, usw.) oder Deadlock (Banker's Algorithm; dieses komische Diagramm da, ...), für die Theoriefragen sollte man Altfragen üben!

>2025W waren die Programmiertests sehr ähnlich wie 2024W. Es sollte sich auf jeden Fall auszahlen, die alten Tests [siehe unten](https://vowi.fsinf.at/wiki/TU_Wien:Betriebssysteme_VU_(Puschner)#Materialien) zu machen oder zumindest anzuschauen, dann findet man sich beim Test viel schneller zurecht. 

## Testinformation
Ein user aus den TU Discord hat gefragt "Worum gings bei den programmiertests eig?"

>der erste ist glaub einfach argumentbehandlung und semaphores + shared memory
und der zweite war halt sockets und fork()


>yes, erster test war argument parsing und semaphore shared memory shenanigans und 2. war sockets (entweder client oder server side) und fork mit child communication (pipes etc.)

---

*This wiki is not maintained any more!* But it is now!

## Exams

* [[erster test]]
* [[Zweiter Test]]

## Exercises

(All) [exercises](https://github.com/promathx/osue-extended) are located here on GitHub.
Please consider our coding guidelines published in the TUWEL course.

* Task 1B: [[dicerace]]
* Task 1B: [[mastermind]]
* Bonustask: Linux Kernel Module [[secvault]]

## Tutorials

* [[OSUE Einführungstutorial]] (the lab basics, in German)
* [[Doxygen Primer]]
* [[Makefile-Tutorial]]
* [[sockets]]
* [[fork/exec and unnamed pipes]]
* [[gdb]] - debugging C programs
* [[strace]] - tracing system calls
* [[Valgrind]] or [[AddressSanitizer]] - diagnosing memory management problems
* Verifying your program: [[splint]]
* [Beej's Guide to Network Programming](http://beej.us/guide/bgnet/)
* [Beej's Guide to GDB](http://beej.us/guide/bggdb/)
* [Beej's Guide to Unix IPC Communication](http://beej.us/guide/bgipc/)

## Under construction

* [[Useful Links]]

## Communication

* [osue@informatik-forum](http://www.informatik-forum.at/forumdisplay.php?141-Betriebssysteme-UE)
* irc: #sysprog@irc.[opentu.net](http://opentu.net) ([browser-client](http://widget.mibbit.com/?server=irc.machts.net&channel=%23sysprog))

## Credits

* Bernhard Frömel
* Ondrej Hošek
* Daniel Prokesch
* Fabjan Sukalia

and thanks to all former tutors and teaching assistants for additions, corrections and suggestions on this wiki.
