\# Uppgift 1 – NFS-server och Linuxklienter



\## Syfte

Syftet var att skapa en NFS-server och två Linuxklienter som kan dela filer via en gemensam katalog.



\## NFS-server

\- Använde Oracle Linux Server 9.8.

\- Installerade NFS med paketet nfs-utils.

\- Skapade katalogen /srv/nfs/shared.

\- Konfigurerade katalogen som en NFS-export.

\- Startade och aktiverade NFS-tjänsten.



\## NFS-klienter

\- Använde Oracle Linux Server på båda klienterna.

\- Installerade NFS-verktyg.

\- Skapade monteringskatalogen /mnt/nfs/shared.

\- Monterade serverns delade katalog på båda klienterna.



\## Test av fildelning

\- Skapade en testfil från klient 1.

\- Kontrollerade att filen fanns på servern.

\- Skapade en testfil från klient 2.

\- Kontrollerade att klient 2 kunde läsa filen från klient 1.

\- Skapade en testfil från servern.

\- Kontrollerade att klient 1 kunde läsa filen från servern.



\## Resultat

Alla tre virtuella maskiner kunde läsa och skriva filer i samma delade katalog. NFS-fildelningen fungerade som förväntat.

