# Achtung: Dieses Wiki ist aus 2019 Ergänzungen sind markiert

* Stoffumfang wie auf der LVA-HP beschrieben:

Programmiersprache C Argumentbehandlung Makefile Sockets

auch wenn getopt nicht in eurem a-teil vorgekommen ist, so ist es teststoff und wird mit an sicherheit grenzender wahrscheinlichkeit verwendet werden muessen. auch wenn ihr beispielsweise keine structs zur loesung eures bsps gebraucht habt, so wurden sie im C-teil gebracht und sind damit teststoff. ihr solltet auch zb einen pointer auf ein array of structs in dem pointer sind an eine funktion uebergeben koennen, ...

* kein internet. schaut euch die man-pages an. wie ruft man sie auf, wie sucht man in ihnen, welche manpages dokumentieren was, wo findet man erklaerungen zu structs,...

AFAIK sind die manpages im labor aktuell, trotzdem: schaut ob eure version der manpages gleich mit der im lab ist (bei alten versionen fehlen eventuell bsps die in neueren versionen vorhanden sind).

* die bewertung ist relativ modular und in teilaufgaben unterteilt fuer die man punkte bekommt. aber achtung: nehmen wir an man loest die erste teilaufgabe und bekommt vom system gesagt dass man 10 punkte hat, dann versucht man die zweite teilaufgabe und erzeugt einen segfault. dann bekommt man keine punkte. egal wo ein segfault auftritt, gibt es dann 0 punkte. ein programm das abstuerzt ist unserer definition nach wertlos. es gibt bei den einsichtnahmen jedes semester studierende die das nicht einsehen. seht es ein und probiert es bei der einsichtnahme nicht einmal. also vlt nach jeder teilaufgabe eine kopie des source files anlegen und dann weiter machen und zum schluss die version abgeben fuer die ihr vom system die meisten punkte bekommen habt. noch ein hint: AFAIK steht zb "git" zur verfuegung, das macht die revisionskontrolle leichter.

* don't panic. es sollte ausreichend zeit sein.


---

## Ergänzung

>ihr solltet auch zb einen pointer auf ein array of structs in dem pointer sind an eine funktion uebergeben koennen


Konkret dazu: AoS, SoA und AoSoA


Wenn man das gesagte 1:1 in C übersetzt kommt das heraus
Teilweise sind array of structures geistig behindert.


Hier 
```C
#include <stdint.h>
#include <stdio.h>
typedef struct Test {
  uint8_t uid;
} Test;

void initialize(Test *data, uint8_t value) { data->uid = value; }

int main(int argc, char **argv) {
  Test test[3] = {0};

  Test *read = &test[0];

  for (int i = 0; i < 3; ++i) 
  {
    Test *loop = &read[i];
    initialize(loop, i * 2);
  }
  // ODER

  for (int i = 0; i < 3; ++i) 
  {
    initialize(&read[i], i * 2);
  }  
  

  for (int i = 0; i < 3; ++i) {
    printf("%d\n", read[i].uid);
  }


  return 0;
}



```

Also das geistig behinderte an der Sache ist die, `read`, was ein pointer ist, derefenziert automatisch bei `read[i]` 
Deshlab muss es bei der Funktion eingelesen werden.


Hier ohne pointer, was effektiv das gleiche ist.
```C
#include <stdint.h>
#include <stdio.h>
typedef struct Test {
  uint8_t uid;
} Test;

void initialize(Test *data, uint8_t value) { data->uid = value; }

int main(int argc, char **argv) {
  Test test[3] = {0};


  for (int i = 0; i < 3; ++i) {
    initialize(&test[i], i * 2);
  }

  for (int i = 0; i < 3; ++i) {
    printf("%d\n", test[i].uid);
  }


  return 0;
}


```


