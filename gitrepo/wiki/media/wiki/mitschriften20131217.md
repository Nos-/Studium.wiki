# Vorlesung vom 17.Dezember #
## Die Belegaufgabe, eine PVL (sobald wie möglich machen und abgeben!) ##
* Plagiate und Orthographiefehler vermeiden
* Tipps
    * ssh und scp auf ilux50 sind hilfreich (idealerweise mit konfiguriertem ssh-Agent)
    * die Datei /var/log/wtmp (eine Binärdatei) auwerten - z.B. per unzip2 (bzw. xz) und last
    * PUTTY und WinSCP für Windows- Nutzer (auf UTF8-Encoding-Einst. wegen Umlauten achten!)

## Weiter in der Vorlesung ##
* Prozezesssteuerung (Fortsetzung)
    * Beendigung
    * Erzeugung
        * fork
        * exec & Co.
    * Steuerung und Prozess-Synchronisation
        * wait (wartet auf Ende eines Kindprozesses; gibts keine Kindproz. wird einfach weitergearb.)
        * eine Prozessanz. und Zeit- Diagramm kann zur Visualisierung nützlich sein
        * Funktionsweise einer einfachen Shell (siehe Bsp. Minishell.c)
    * Unterschied zwischen Linux und Windows
        * Linux: Prozesshierarchie mit fork, exec und wait
        * Windows: keine hierarchischen Prozesse, stattdessen CreateProcess, Threads & Co.
* Interprozesskommunikation
  (Inter Process Communication (kurz: IPC))
    * z.B. die Pipe (Befehl1 | Befehl2), welche die Standardin /-out durchreicht
    * s.a. Nachrichten, Signale, shared memory, Dateien, Sockets, Mailboxen, Clipborads, Message Passing Interface (kurz: MPI) etc.
    * Authetifizierung zw. Prozessen
    * Kommunikationsbeziehungen
        * Anzahl der Teilnehmer
        * uni- / bidirektional
        * lokale und entfernte Komm.
        * (in)direkte Komm.
    * (a)synchrone Komm.
        * synchron wartet auf Fertigstellung (blockiert also! - Standardfall für Komm. in Unix)
        * asynchron ("fire and forget", kein "Deadlock" möglich, komplizierter zu programmieren)

