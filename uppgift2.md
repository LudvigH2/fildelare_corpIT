\# Uppgift 2 – Vagrant



\## Syfte

Syftet var att använda Vagrant för att skapa tre virtuella maskiner på min Windows-dator. En maskin fungerar som NFS-server och två som klienter.



\## Genomförande

Jag skapade en Vagrantfile där jag konfigurerade tre virtuella maskiner med Oracle Linux.



Maskinerna fick följande inställningar:



| Maskin | IP-adress | RAM |

|---|---|---|

| nfs-server | 192.168.56.10 | 1024 MB |

| nfs-client1 | 192.168.56.11 | 1024 MB |

| nfs-client2 | 192.168.56.12 | 1024 MB |



Jag använde VirtualBox som virtualiseringsplattform och gav varje maskin ett eget hostname och en privat IP-adress.



\## Kommandon



För att starta maskinerna använde jag:



&#x20;   vagrant up



För att kontrollera statusen använde jag:



&#x20;   vagrant status



Alla tre virtuella maskiner startade och visades som running.



\## Resultat

Jag har tre virtuella maskiner med Oracle Linux 9.8 som används för NFS-servern och de två klienterna. Maskinerna kommunicerar via ett privat nätverk och kan dela filer med varandra genom NFS.

