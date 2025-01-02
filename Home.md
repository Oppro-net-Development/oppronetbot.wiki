# Inhaltsverzeichnis

1. [Einleitung](#einleitung)  
2. [Commands](#commands)  
   2.1. [Moderation](#moderation)

---
<h1 align="center">
    Version V1 Preview!<br>
</h1>

<h4 align="center">
    Owner und developer ist <a href="https://github.com/Medicopter117">Medicopter 117</a>
    <br>
</h4>


# Einleitung

**OPPRO.NET ManagerBot** ist ein vielseitiger Discord-Bot, entwickelt von **OPPRO.NET Development**, der eine Reihe von hilfreichen Funktionen zur Servermoderation und Verwaltung bietet. Er wurde speziell für Serveradministratoren und Moderatoren entwickelt, um die Arbeit auf dem Server zu erleichtern. Mit einer Vielzahl von Befehlen ermöglicht der Bot eine effiziente Verwaltung von Benutzern, Kanälen und Nachrichten. Egal ob für kleine Communities oder größere Server, der ManagerBot bietet eine maßgeschneiderte Lösung für die Moderation und das Servermanagement.

---

# Commands
### Moderation
| Befehl              | Beschreibung                          |
|---------------------|--------------------------------------|
| `/moderation ban [User] [reason]`       | Bannt einen Nutzer vom Server.        |
| `/moderation kick [User] [reason]`      | Entfernt einen Nutzer vom Server.     |
| `/moderation mute [User] [reason]`      | Stummschaltet einen Nutzer.           |
| `/moderation unmute [User]`    | Hebt das Stummschalten auf.           |
| `/moderation warn [User] [reason]` | Warne einen User |
| `/moderation warn_list [User]` | zeige die warns einen Users an |
| `/moderation unwarn [user] [index]` | nehme die warns einen User zurück |
| `/moderation clear [amount]` | Lösche Nachrichten |
| `/moderation mute [User] [reason]` | Muted ein user |
| `/moderation unmute [User]` | Unmute ein User |
| `/moderation [channel]`| Sperre einen Kanal |
| `/moderation unlock [channel]` | hebt die Sperre auf |
| `/moderation unban [User/ID]` | Entbanne ein User |
| `/moderation lockdown` | Sperrt alle Kanäle |
| `/moderation unlockdown` | hebt den Lockdown auf
|`/moderation slowmode [channel] [seconds]`| setze ein Slowmode |

### Moderation Report
| Befehl              | Beschreibung                          |
|---------------------|--------------------------------------|
| `/set_report_channel [channel]` | Setze einenn Report channel |
| `/get_report_channel` | bekomme den Report channel |
| `/report [reason] [user]` | Reportet einen User |

### Moderation Notizen
| Befehl              | Beschreibung                          |
|---------------------|--------------------------------------|
| `/notizen create [user] [notiz] ` | Erstelle eine Notiz für einen User |
| `/notizen view [user]` | Zeige alle Notizen für einen User |
| `/notizen delete [user]` | Lösche alle Notizen für einen User |


# Wie setze ich das alles auf?
Du kannst den Code auf den GitHub nutzen aber dazu brauchst du ein paar Sachen

1.

Lade dir [PyCharm](https://www.jetbrains.com/pycharm/download/?section=windows) runter.

2.
Lade dir [Python](https://www.python.org/downloads/) runter

3.
Lade dir die Sachen runter:

`pip install py-cord`
dies eine Libray für Discord und ist ein Fork von discord.py

`pip install ezcord`
lädt ezcord von Codingkeks runter und macht es einfacher zu coden

`pip install aioqlite`
damit kannst du Datenbanken erstellen