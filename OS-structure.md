## [Kernel](https://en.wikipedia.org/wiki/Kernel_(operating_system))
### [Kernel Definition](https://web.archive.org/web/20061208185439/http://www.linfo.org/kernel.html)
Tasks of a Kernel

Der Kernel abstrahiert die Hardware indem er eine eine einheitliche [Schnittstelle](https://de.wikipedia.org/wiki/Schnittstelle) ([API](https://de.wikipedia.org/wiki/Programmierschnittstelle)) zur Verfügung stellt, die unabhängig von der Rechnerarchitektur ist. Linux ist dabei ein modularer [monolithischer Kernel](https://de.wikipedia.org/wiki/Monolithischer_Kernel) und zuständig für [Speicherverwaltung](https://de.wikipedia.org/wiki/Speicherverwaltung), [Prozessverwaltung](https://de.wikipedia.org/wiki/Scheduling), [Multitasking](https://de.wikipedia.org/wiki/Multitasking), Lastverteilung, Sicherheitserzwingung und Eingabe/Ausgabe-Operationen auf verschiedenen Geräten.

Der Kernel ist ein Betriebssystemkern und darf nicht als das eigentliche [Betriebssystem](https://de.wikipedia.org/wiki/Betriebssystem) verstanden werden. Dieses setzt sich aus dem Kernel und weiteren grundlegenden Bibliotheken und Programmen (die den Computer erst bedienbar machen) zusammen.

![Kernel Tasks Overview](https://upload.wikimedia.org/wikipedia/commons/4/46/Linux_Kernel_Struktur.svg)

Ablauf [Booting](https://en.wikipedia.org/wiki/Booting):
![Ablauf des Bootvorganges](https://upload.wikimedia.org/wikipedia/commons/5/52/Linux-bootvorgang.svg)

## [Bootloader](https://en.wikipedia.org/wiki/Bootloader)

## System Calls
The kernel provides basic services for all other parts of the operating system, typically including memory management, process management, file management and I/O (input/output) management (i.e., accessing the peripheral devices). These services are requested by other parts of the operating system or by application programs through a specified set of program interfaces referred to as [System Calls](https://en.wikipedia.org/wiki/System_call).


additional sources

[How to Geek: Linux ](https://www.howtogeek.com/category/linux/)