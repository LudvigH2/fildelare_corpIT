# Fildelaren – NFS och Vagrant

## Projektbeskrivning
I det här projektet har jag byggt en lösning för fildelning mellan flera Linuxmaskiner med hjälp av NFS.

Jag har skapat en NFS-server och två klienter. Klienterna kan ansluta till serverns delade katalog och läsa och skriva filer.

Med hjälp av Vagrant har jag även automatiserat skapandet av de tre virtuella maskinerna i VirtualBox.

## Miljö
- VirtualBox
- Vagrant
- Oracle Linux Server
- NFS
- Windows 11

## Virtuella maskiner

| Maskin | IP-adress | Funktion |
|---|---|---|
| nfs-server | 192.168.56.10 | NFS-server |
| nfs-client1 | 192.168.56.11 | NFS-klient |
| nfs-client2 | 192.168.56.12 | NFS-klient |

## Dokumentation
- [Uppgift 1 – NFS-server och klienter](uppgift1.md)
- [Uppgift 2 – Vagrant](uppgift2.md)
- [Reflektioner](reflektioner.md)

## Resultat
Alla tre maskiner kan använda samma delade katalog på NFS-servern. Jag har testat att skapa filer från både servern och klienterna samt kontrollera att filerna går att läsa från de andra maskinerna.

De virtuella maskinerna kan startas med kommandot `vagrant up`.