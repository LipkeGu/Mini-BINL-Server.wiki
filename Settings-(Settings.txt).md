**CurrentIDs**

`CurrentIDs: 41`

_Setzt eine benutzerdefinierte Zahl als Startwert für Request-IDs._

**PollIntervall**

`PollIntervall: 2`

_Der Client soll die angegebene Dauer von Sekunden warten, bis dieser eine neue Anfrage startet._

**TFTPRetryCount**

`TFTPRetryCount: 5`

_Gibt an, wie oft ein Client versucht den Server zu kontaktieren._

Beispiel: `PollIntervall` * `TFTPRetryCount` 

**AllowUnknownClients**

`AllowUnknownClients: 1`

_Legt fest, ob der WDS Server einem unbekannten Client anworten soll._

_Unbekannte Clients sind Clients, welche nicht in Clients.txt gelistet sind._


**ShowClientRequests**

`ShowClientRequests: 0`

_Zeigt wenn aktiviert, anfragen von Unbekannten Clients an._

Beispiel:

`======== WDS (Request #41) ========`

`MAC: 00:0C:29:92:4A:F3`

`====================================`

**DefaultAction**

`DefaultAction: 5`

_Aktion welche der Server ausführt, wenn keine Aktion für einen Client definiert wurde._

`1 = Approval`

`3 = Referral`

`5 = Abort PXE request`

**DefaultMode**

`DefaultMode: 2`

_Legt den angegebenen Modus fest, wenn kein Modus für einen Client definiert wurde._

`0 = RIS (Legacy)`

`1 = WDS`

`2 = Unbekannt (PXELinux)`

**VersionQuery**

`VersionQuery: 0`

_Weist WDSNBP an, auch die Versionsnummer zu übermitteln, wenn es die Client-Informationen sendet._