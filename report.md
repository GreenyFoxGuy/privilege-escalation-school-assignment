Eskalace byla možná, jelikož příkaz sysreport, který měl suid bit, volal /usr/bin/id. A jelikož do /usr/bin bylo možné přidávat a upravovat soubory, stačilo jen nahradit soubor id za soubor, který mi přečetl soubor /home/spravce/.flag.
UID je přímí id uživatele, zatímco EUID je nastavitelný id, který se využívá ke spouštění více privilegovaných binárních souborů (su, passwd).
Nejjednodušší prevencí tohoto útoku by bylo zakázat úpravy ve /usr/bin.
