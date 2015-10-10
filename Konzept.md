# FreeDMR - Ein freies, offenes DMR-Netzwerk für den Amateurfunk
## Zielsetzung
Tools schaffen, mit denen man ein offenes und freies DMR-Netzwerk mit möglichst 
geringen Kosten aufbauen kann.

## Hardware
Mögliche Hardware-Komponenten:
- DV4mini
- DV4
- HackRF mit 4FSK-(De-)Modulation in GNU Radio und einer DV4mini-Emulation um die selbe Software verwenden zu können?

## Software
### Plattform
Die erste Version sollte unter Linux laufen, da dies die Nutzung stromsparender Einplatinen-
Computer wie des Raspberry Pi erlaubt. Ausserdem passt Linux am besten zum Konzept eines 
freien und offenen Systems und die Informationen zu Schnittstellen sind gut dokumentiert.
Später können ggf. auch noch andere Systeme wie Windows und andere Unixe unterstützt werden.

### Module
#### Hardware-Schnittstelle „DV4mini-server“
Einfaches Kommandozeilen-Programm, das den DV4mini sucht und initialisiert und 
anderen Programmen per TCP/IP Zugriff auf den Stick ermöglicht. Auf diese Weise kann 
der Stick wahlweise auf dem selben Host, aber auch abgesetzt auf einem anderen 
Rechner laufen.
Die Schnittstelle stellt den rohen, demodulierten Bitstrom zur Verfügung und nimmt 
ebensolche zum Senden entgegen. Über Steuerbefehle können auch Frequenz und 
Sendeleistung des Sticks eingestellt werden. Wieviel Abstraktion hier nötig ist, muss man 
noch schauen. Der DV4mini ist programmiertechnisch im wesentlichen eine serielle 
Schnittstelle und wird durch einfache Bytefolgen angesprochen.

#### DMR-Stack
Der DMR-Stack dekodiert den Bitstream in DMR-Frames gemäß der DMR-Spezifikation. Dazu muss zunächst nach den Sync-Bitfolgen gesucht werden, welche sich in der Mitte der Zeitschlitze befinden. Anschließend kann der Rest des Frames drumherum konstruiert werden. Es müssen zumindest die Absender- und Empfänger-Informationen dekodiert werden. Eine grundlegende CRC-Prüfung ist wahrscheinlich ebenfalls ratsam.

Die DMR-Frames werden per TCP/IP an den DMR-Switch weitergeschickt.

#### DMR-Switch
Der DMR-Switch empfängt die fertig geparsten DMR-Frames von mehreren DMR-Stacks und verteilt sie auf die jeweils anderen DMR-Stacks. Im ersten Schritt geht jeder DMR-Frame an alle Empfänger. In späteren Versionen ist es auch denkbar, dass die DMR-Stacks dem DMR-Switch mitteilen, an welchen DMR-IDs und TGs sie interessiert sind oder der Switch dies aus einer Konfigurationsdatei/Datenbank entnimmt.