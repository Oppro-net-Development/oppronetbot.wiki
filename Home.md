# Inhaltsverzeichnis

1. [Einleitung](#einleitung)  
2. [Commands](#commands)  
   2.1 [Moderation](#moderation)  
   2.2 [Moderation Report](#moderation-report)  
   2.3 [Moderation Notizen](#moderation-notizen)  
3. [Setup-Anleitung](#setup-anleitung)

---

<h1 align="center">  
    Version V1 Preview!  
</h1>

<h4 align="center">  
    Owner und Developer: <a href="https://github.com/Medicopter117">Medicopter 117</a>  
</h4>

---

# Einleitung  

Der **OPPRO.NET ManagerBot** ist ein vielseitiger Discord-Bot, der von **OPPRO.NET Development** entwickelt wurde.  

Mit einer breiten Palette an Funktionen unterstützt er Serveradministratoren und Moderatoren bei der effizienten Verwaltung von Benutzern, Kanälen und Nachrichten. Der Bot ist für alle Servergrößen geeignet – egal ob für kleine Communities oder große Server.  

**Highlights:**  
- **Leistungsstarke Moderationstools**  
- **Flexible Anpassungsmöglichkeiten**  
- **Einfache Einrichtung**  

---

# Commands  

### Moderation  
| **Befehl**                      | **Beschreibung**                              |  
|----------------------------------|----------------------------------------------|  
| `/moderation ban [User] [reason]`   | Bannt einen Nutzer vom Server.                |  
| `/moderation kick [User] [reason]`  | Entfernt einen Nutzer vom Server.             |  
| `/moderation mute [User] [reason]`  | Stummschaltet einen Nutzer.                   |  
| `/moderation unmute [User]`         | Hebt das Stummschalten eines Nutzers auf.     |  
| `/moderation warn [User] [reason]`  | Warnt einen Nutzer.                           |  
| `/moderation warn_list [User]`      | Zeigt die Warnungen eines Nutzers an.         |  
| `/moderation unwarn [user] [index]` | Entfernt eine spezifische Warnung eines Nutzers. |  
| `/moderation clear [amount]`        | Löscht die angegebenen Nachrichten im Chat.   |  
| `/moderation [channel]`             | Sperrt einen Kanal.                          |  
| `/moderation unlock [channel]`      | Hebt die Sperrung eines Kanals auf.           |  
| `/moderation unban [User/ID]`       | Entbannt einen Nutzer.                       |  
| `/moderation lockdown`              | Sperrt alle Kanäle auf dem Server.           |  
| `/moderation unlockdown`            | Hebt die Server-Sperrung auf.                |  
| `/moderation slowmode [channel] [seconds]` | Aktiviert den Slowmode für einen Kanal. |  

### Moderation Report  
| **Befehl**                   | **Beschreibung**                      |  
|-------------------------------|----------------------------------------|  
| `/set_report_channel [channel]` | Legt den Report-Kanal fest.           |  
| `/get_report_channel`          | Zeigt den aktuell gesetzten Report-Kanal an. |  
| `/report [reason] [user]`      | Meldet einen Nutzer mit einem Grund.  |  

### Moderation Notizen  
| **Befehl**                  | **Beschreibung**                              |  
|------------------------------|----------------------------------------------|  
| `/notizen create [user] [notiz]` | Erstellt eine Notiz für einen Nutzer.       |  
| `/notizen view [user]`         | Zeigt alle Notizen eines Nutzers an.         |  
| `/notizen delete [user]`       | Löscht alle Notizen eines Nutzers.           |  

---

# Setup-Anleitung  

Folge diesen Schritten, um den Bot auf deinem Server einzurichten:  

1. **Installiere die notwendigen Programme:**  
   - Lade dir [PyCharm](https://www.jetbrains.com/pycharm/download/?section=windows) herunter – eine Entwicklungsumgebung für Python.  
   - Lade dir [Python](https://www.python.org/downloads/) herunter – die Programmiersprache, die der Bot nutzt.  

2. **Installiere die erforderlichen Libraries:**  
   - **Py-Cord:**  
     ```bash  
     pip install py-cord  
     ```  
     Eine Fork von Discord.py für die Kommunikation mit Discord.  

   - **Ezcord:**  
     ```bash  
     pip install ezcord  
     ```  
     Ein Framework von Codingkeks, das das Coden vereinfacht.  

   - **AioSQLite:**  
     ```bash  
     pip install aioqlite  
     ```  
     Ermöglicht die Nutzung von Datenbanken.  

3. **Lade den Code:**  
   Lade den Bot-Code von [GitHub](https://github.com/Oppro-net-Development) herunter und folge den Anweisungen in der README-Datei.  

