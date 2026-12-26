# PhotoCast — Beschreibung des Systems

PhotoCast ist eine Anwendung für Android-Telefone ohne Google-Dienste, die Fotos
und Videos aus der Galerie des Telefons auf einem Fernseher zeigt. Sie kann dazu
einen vorhandenen Chromecast ansprechen oder den eigenen Empfänger „PhotoCast TV",
der auf einem Amazon Fire TV Stick läuft. Die App zeigt die Medien als Zeitachse
und in Alben, im Betrachter mit Blättern, Zoom und Diashow; was am Telefon zu sehen
ist, erscheint im Gleichschritt auch am Fernseher. Sie arbeitet ohne Konten, ohne
Cloud und ohne Werbung — die Medien verlassen das eigene Netz nicht.

Dieses Dokument beschreibt Aufbau und Verhalten von PhotoCast in Worten und
Klartext-Pseudocode. Es enthält keinen Programmcode und keine Gestaltungsangaben.
Es ist in Teile gegliedert, die einzeln gelesen werden können.

---

## Teil I — Zweck und Grundsätze

PhotoCast zeigt Fotos und Videos, die auf einem Android-Telefon liegen, auf einem
Fernseher. Es gibt zwei Wege dorthin:

1. **Chromecast** — ein im Handel erhältliches Empfangsgerät, das nach dem
   Cast-Protokoll angesprochen wird.
2. **PhotoCast TV** — eine eigene Empfangsanwendung, die auf einem Amazon
   Fire TV Stick läuft und über ein eigenes, einfaches Netzprotokoll bedient wird.

Grundsätze, die für alle Teile gelten:

- Keine Google-Dienste. Das Telefon läuft auf einem entgoogelten Android
  (GrapheneOS); es gibt keine Play-Dienste, keine Konten, keine Cloud.
- Keine Fremdanwendungen mit Werbung. Der Empfänger ist selbst gebaut.
- Keine Speicherung auf dem Fernseher über die Wiedergabe hinaus.
- Der Fernseher zeigt, was das Telefon zeigt. Beide sollen im Gleichschritt
  laufen: Öffnen, Weiterblättern und Diashow werden übertragen.
- Bilder gehen in einer für den Fernseher ausreichenden Größe über die Leitung,
  nicht in Kameraauflösung.

---

## Teil II — Begriffe und Rollen

| Begriff | Bedeutung |
|---|---|
| Sender | Die Anwendung auf dem Telefon. Sie zeigt die Galerie und schickt Medien. |
| Chromecast-Empfänger | Ein Gerät, das das Cast-Protokoll versteht (hier: ein Gerät der ersten Generation). |
| PhotoCast-TV-Empfänger | Die eigene Empfangsanwendung auf dem Fire TV Stick. |
| Medium | Ein Foto oder ein Video, das in der Galerie des Telefons liegt. |
| Element | Ein Eintrag der Medienliste: Kennung, Adresse, Typ, Name, Größe, Zeitpunkt. |
| Seite | Die im Betrachter gerade sichtbare Position in der Medienliste. |
| Ziel | Das aktuell gewählte Ausgabegerät: entweder ein Chromecast oder ein PhotoCast TV. |
| Übertragung | Der Vorgang, ein Medium zum Ziel zu bringen und dort abzuspielen. |
| Kopplung | Das einmalige Bekanntmachen von Sender und Empfänger. |
| Aufbereitung | Das Verkleinern und Umwandeln eines Bildes vor der Übertragung. |

---

## Teil III — Systemüberblick

### III.1 Bestandteile

    Telefon
      Galerie        Übersicht aller Medien, nach Tagen geordnet
      Betrachter     Vollbild eines Mediums, Blättern, Diashow
      Auswahl        Mehrfachauswahl mit Aktionen
      Sender-Kern    Entscheidet, welches Ziel angesprochen wird
      Cast-Teil      Spricht das Cast-Protokoll
      TV-Teil        Spricht das eigene Netzprotokoll
      Aufbereitung   Verkleinert und wandelt Bilder

    Netz
      Erkennung      Diensterkennung im lokalen Netz (beide Richtungen)
      Übertragung    Direkte Verbindung zum Ziel

    Fernseher
      PhotoCast TV   Dienst, Protokollschnittstelle, Wiedergabe

    Rechner (optional)
      Steuerwerkzeug Schickt Medien vom Rechner an den Fernseher

### III.2 Netzbedingungen

Die Geräte stehen in zwei Netzen:

- Das Telefon hängt am Hauptnetz.
- Der Fire TV Stick hängt hinter einem zweiten Router in einem eigenen Netz.

Daraus folgen zwei harte Regeln, die das ganze System prägen:

1. **Das Telefon erreicht den Fernseher.** Verbindungen vom Hauptnetz in das
   Fernsehnetz sind möglich.
2. **Der Fernseher erreicht das Telefon nicht.** Der Rückweg ist gesperrt;
   Verbindungsversuche laufen in eine Zeitüberschreitung.

Deshalb gilt: **Der Sender schiebt, der Empfänger holt nicht.** Alles, was auf
dem Fernseher erscheinen soll, wird vom Telefon oder vom Rechner dorthin
übertragen. Ein Verweis auf eine Adresse beim Telefon funktioniert nur, wenn
beide Geräte im selben Netz stehen — das ist der Sonderfall, nicht die Regel.

Die Diensterkennung im Netz arbeitet mit Rundrufen. Diese kommen über die
Netzgrenze nur unzuverlässig durch. Deshalb merkt sich der Sender das zuletzt
benutzte Ziel und bietet es auch dann an, wenn die Erkennung nichts findet.

---

## Teil IV — Die Anwendung auf dem Telefon

### IV.1 Aufgaben

Die Anwendung hat drei Ansichten und zwei Ausgabeziele.

    Ansichten
      Galerie     Raster aller Medien, nach Tagen gruppiert
      Betrachter  Vollbild, Blättern, Zoom, Diashow
      Auswahl     Mehrfachauswahl mit Aktionsleiste

    Ziele
      Chromecast
      PhotoCast TV

Welches Ziel gilt, merkt sich die Anwendung dauerhaft. Ein neu gewähltes Ziel
ersetzt das vorherige.

### IV.2 Medienliste

Die Liste wird aus der Medienablage des Systems gelesen: Bilder und Videos,
neueste zuerst. Je Element werden Kennung, Adresse, Typ, Anzeigename, Größe,
Aufnahmezeitpunkt und bei Videos die Dauer erfasst.

    LADE MEDIEN
      frage die Medienablage nach Bildern und Videos
      für jeden Eintrag:
        übernimm Kennung, Adresse, Typ, Name, Größe, Zeitpunkt, Dauer
      sortiere absteigend nach Zeitpunkt
      liefere die Liste

Die Liste wird nach Tagen gruppiert. Jede Gruppe trägt eine Überschrift, die
den Tag benennt — für den laufenden Tag und den Vortag mit eigenem Wort, sonst
mit Datum.

    GRUPPIERE NACH TAG
      für jedes Element:
        bestimme den Kalendertag aus dem Zeitpunkt in der Zeitzone des Geräts
      fasse Elemente desselben Tages zusammen
      beschrifte die Gruppe: heute / gestern / Datum
      liefere die Gruppen in absteigender Reihenfolge

### IV.3 Alben

Alben entstehen aus den Ordnern der Medienablage. Jedes Album hat einen Namen,
ein Vorschaubild (das neueste Element) und eine Anzahl. Systemordner werden
zuerst geführt, danach eigene, jeweils nach Anzahl.

    LADE ALBEN
      lies aus der Medienablage die Ordnernamen der Bilder und Videos
      gruppiere die Elemente nach Ordner
      je Ordner: Name, neuestes Element als Vorschau, Anzahl
      sortiere: bekannte Systemordner zuerst, dann absteigend nach Anzahl

Ein Album zu öffnen zeigt dieselbe Tagesgliederung, nur auf die Elemente dieses
Albums beschränkt.

### IV.4 Betrachter und Gleichschritt

Der Betrachter zeigt ein Medium bildschirmfüllend. Wischen blättert, ein
Doppeltipp zoomt, zwei Finger zoomen stufenlos, im Zoom verschiebt ein Finger
das Bild. Videos laufen mit Ton und eigener Steuerung.

Für den Gleichschritt mit dem Fernseher gilt:

- Beim Öffnen des Betrachters wird die aktuelle Seite übertragen, sofern ein
  TV-Ziel gemerkt ist.
- Nach jedem Seitenwechsel wird die neue Seite übertragen.
- Wird die Anwendung wieder in den Vordergrund geholt und hat sich die Seite
  geändert, wird erneut übertragen.
- Übertragen wird erst eine kurze Ruhepause nach dem letzten Wischen. Schnelles
  Durchblättern lädt daher nur die stehengebliebene Seite.
- Eine Seite, die bereits übertragen wurde, wird nicht erneut übertragen.
- Ein Chromecast-Ziel wird nicht automatisch bespielt; dort geschieht alles auf
  Knopfdruck.

**Zoom:** Wird im Betrachter gezoomt, zeigt der Fernseher nach Abschluss der Geste
den **sichtbaren Ausschnitt** des Bildes, nicht das ganze Bild. Während der Geste
wird nichts gesendet; erst nach einer kurzen Ruhe. Wird auf die volle Ansicht
zurückgezoomt, geht wieder das ganze Bild hinüber. Der Maßstab ist Teil des
Merkers gegen Doppelsendung, damit der Seitenabgleich nicht hinterher das
Vollbild schickt.

    BEI ENDE EINER ZOOM- ODER VERSCHIEBE-GESTE
      warte eine kurze Ruhepause
      wenn kein TV-Ziel gemerkt ist: ende
      wenn Maßstab nahe 1: Ausschnitt = ganzes Bild
      sonst: berechne den sichtbaren Anteil des Bildes (links, oben, rechts, unten)
      wenn dieser Ausschnitt zuletzt übertragen wurde: ende
      übertrage den Ausschnitt (Teil X.5)

    BEI SEITENWECHSEL ODER ÖFFNEN ODER RÜCKKEHR
      merke den Auslöser
      warte eine kurze Ruhepause
      wenn kein TV-Ziel gemerkt ist: ende
      wenn noch gewischt wird oder eine Übertragung läuft: warte
      wenn die Anwendung nicht im Vordergrund ist: ende
      lies die aktuelle Seite
      wenn diese Seite zuletzt übertragen wurde: ende
      markiere die Seite als übertragen
      übertrage sie (siehe Teil IX)

### IV.5 Zoomen im Betrachter

Der Betrachter lässt sich vergrößern. Das geschieht mit zwei Fingern oder mit
einem Doppeltipp.

    ZWEI FINGER AUFZIEHEN
      Maßstab wächst oder schrumpft mit dem Abstand der Finger
      Grenzen: einfach bis fünffach
      das Bild folgt der Mitte zwischen den Fingern

    DOPPELTIPP
      bei voller Ansicht: vergrößere auf das Zweieinhalbfache, um den Tipp-Punkt
      bei vergrößerter Ansicht: zurück auf volle Ansicht

    EIN FINGER BEI VERGRÖSSERTER ANSICHT
      verschiebt den sichtbaren Ausschnitt
      das Bild lässt sich nicht über den Rand hinausziehen; es bleibt kein leerer
      Rand stehen

    GRENZEN UND ZUSAMMENSPIEL MIT DEM BLÄTTERN
      bei voller Ansicht blättert Wischen zur nächsten Seite
      bei vergrößerter Ansicht verschiebt Wischen zuerst das Bild
      erst wenn das Bild am Rand angekommen ist, blättert weiteres Wischen
      beim Seitenwechsel wird der Maßstab auf die volle Ansicht zurückgesetzt

Während der Geste wird nichts an den Fernseher gesendet; erst nach ihrem Ende
greift der Gleichschritt (Abschnitt IV.4, „Zoom").

### IV.6 Diashow

Die Diashow blättert in festem Takt weiter. Sie läuft am Telefon und, wenn ein
Ziel besteht, auch dort. Ist eine Übertragung noch nicht abgeschlossen, setzt
der nächste Takt aus, damit sich Übertragungen nicht überholen.

    DIASHOW-TAKT
      warte den Takt ab
      wenn eine Übertragung läuft: beginne den Takt neu
      blättere zur nächsten Seite
      übertrage sie, wenn ein Ziel besteht

### IV.7 Auswahl

Langes Drücken startet die Auswahl. Ein Zähler nennt die Anzahl, die Aktionsleiste
bietet Senden, Löschen und „an den Fernseher senden“. Die letzte Aktion schickt
das erste ausgewählte Element an das gemerkte Ziel; besteht keines, wird die
Geräteauswahl geöffnet.

### IV.8 Ziele wählen

Die Geräteauswahl zeigt zwei Bereiche:

    Chromecast           gefundene Cast-Geräte
    Fire TV / PhotoCast TV
                         das gemerkte Ziel (immer, mit Erreichbarkeitsprüfung)
                         zusätzlich gefundene Empfänger

Das gemerkte Ziel wird beim Öffnen einmal kurz befragt, ob es antwortet. Antwortet
es, gilt es als erreichbar; sonst erscheint es mit einem Hinweis. Ein Tippen
wählt es sofort, ohne erneute Kopplung.

Ein manueller Eintrag erlaubt es, Adresse und Anschluss eines Empfängers von Hand
zu setzen — für Fälle, in denen die Erkennung nicht durchkommt.

---

## Teil V — Übertragung zum Chromecast

### V.1 Wesen

Der Chromecast empfängt keinen Datenstrom vom Sender, sondern einen **Verweis**.
Der Sender nennt eine Adresse, das Gerät holt das Medium selbst ab und spielt es.
Daraus folgen zwei Bedingungen:

- Das Gerät muss den Sender erreichen können. Stehen beide im selben Netz, ist
  das gegeben.
- Der Sender muss während der Wiedergabe erreichbar bleiben, weil das Gerät die
  Daten von ihm bezieht.

Für Bilder richtet der Sender einen kleinen Auslieferdienst ein: Er stellt die
aufbereiteten Bilder unter einer Adresse bereit und nennt diese Adresse dem
Gerät.

### V.2 Ablauf

    VERBINDE MIT CAST-GERÄT
      öffne eine gesicherte Verbindung zum Anschluss des Geräts
      melde sich als Steuerteilnehmer an
      starte die Wiedergabe-Anwendung des Geräts
      merke sich die Kennung der gestarteten Anwendung
      melde sich bei dieser Anwendung an
      halte die Verbindung mit regelmäßigen Lebenszeichen wach

    SPIELE MEDIUM
      bereite das Bild auf (siehe Teil X)
      stelle es im Auslieferdienst bereit
      nenne dem Gerät Adresse, Typ und Titel
      prüfe, ob das Gerät die Wiedergabe aufgenommen hat

### V.3 Grenzen

- **Bilder:** Der Cast-Empfänger stellt Standbilder höchstens in einer Fläche von
  1280 auf 720 Bildpunkten dar. Das ist eine Eigenschaft seines eingebauten
  Wiedergabeprogramms und gilt **unabhängig von der Ausrichtung** — ein
  Hochformatbild wird genauso heruntergerechnet wie ein Querformatbild. Mehr
  Auflösung anzuliefern ändert daran nichts, deshalb bereitet die Anwendung für
  diesen Weg zusätzlich auf 1280 auf 720 auf.
- **Diese Grenze betrifft nur den Chromecast.** Der eigene Empfänger (PhotoCast TV,
  Teil VII) hat sie nicht: Er zeigt Bilder in der Auflösung des Bildschirms. Die
  Aufbereitung auf 1920 Bildpunkte (Teil X) ist für diesen Weg gedacht und
  liefert dort die volle Schärfe.
- **Videos** laufen in den Formaten, die das Gerät beherrscht; bei der ersten
  Gerätegeneration sind das Auflösungen bis 1080 Bildpunkte Höhe mit Ton in den
  üblichen Verfahren. Eine Umwandlung von Videos findet nicht statt.
- Der Sender verweigert die Verbindung, wenn Sender und Gerät in verschiedenen
  Netzen stehen; die manuelle Adresseingabe umgeht diese Prüfung.

---

## Teil VI — Übertragung zu PhotoCast TV

### VI.1 Wesen

Der eigene Empfänger holt nichts ab. Der Sender **überträgt die Daten selbst**
und nennt dem Empfänger anschließend nur noch eine Kennung. Damit spielt es keine
Rolle, dass der Fernseher das Telefon nicht erreichen kann.

Der Empfänger bietet dafür eine kleine Schnittstelle über das Netzprotokoll
HTTP an. Sie hat fünf Aufgaben:

| Aufgabe | Aufruf | Zweck |
|---|---|---|
| Auskunft | Abfrage der Gerätebeschreibung | sagt, ob der Dienst läuft |
| Zustand | Abfrage des Wiedergabezustands | nennt, was gerade läuft |
| Kopplung | Anmeldung | nicht mehr erforderlich (siehe VI.4) |
| Übertragung | Senden der Datei | legt das Medium beim Empfänger ab |
| Wiedergabe | Anstoßen der Wiedergabe | zeigt das abgelegte Medium |

### VI.2 Übertragung einer Datei

Der Sender liest die Datei und schickt sie in einem Stück, ohne sie vollständig
im Speicher zu halten. Der Empfänger schreibt sie in seinen Zwischenspeicher und
antwortet mit einer Kennung.

    SENDE DATEI (Datei, Typ, Name)
      öffne eine Verbindung zum Empfänger
      nenne Name und Typ als Beiwerk der Adresse
      nenne die genaue Länge der Datei
      schreibe die Datei in Blöcken
      lies die Antwort
      wenn die Antwort eine Kennung enthält: liefere die Kennung
      sonst: melde den Fehler mit dem Antwortcode

### VI.3 Wiedergabe anstoßen

    SPIELE AB (Kennung, Typ, Titel)
      schicke Kennung, Typ und Titel an den Empfänger
      wenn die Antwort Erfolg meldet: fertig
      sonst: melde den Fehler

Der Empfänger ersetzt damit die laufende Wiedergabe. Er holt die Datei aus seinem
Zwischenspeicher, zeigt Bilder bildschirmfüllend und spielt Videos mit Ton.

### VI.4 Kopplung und Zugang

Ursprünglich verlangte der Empfänger eine vierstellige Kennzahl, die auf dem
Fernseher angezeigt wurde, und gab danach ein Merkmal aus, das der Sender bei
jeder Anfrage mitschickte. Diese Sperre ist **abgeschaltet**:

- Der Empfänger meldet, dass keine Anmeldung nötig ist.
- Übertragung und Wiedergabe nehmen Anfragen ohne Merkmal an.
- Der Bildschirm des Empfängers zeigt keine Kennzahl mehr, sondern den Hinweis,
  dass ohne Sperre jedes Gerät im eigenen Netz senden darf.

Damit ist der Zugang bewusst offen. Das ist nur in einem vertrauenswürdigen
eigenen Netz vertretbar.

### VI.5 Zwischenspeicher und Aufräumen

Der Empfänger legt Übertragungen in einem eigenen Ordner ab. Er behält höchstens
zehn Stück und löscht danach die ältesten. Beim Start des Dienstes wird der Ordner
geleert. Eine Datei gilt erst als vorhanden, wenn sie vollständig geschrieben
wurde; bis dahin trägt sie einen eigenen Zwischennamen.

### VI.6 Fehlerfälle

| Lage | Verhalten |
|---|---|
| Länge fehlt oder ist null | Anfrage wird abgelehnt |
| Datei größer als die Obergrenze | Anfrage wird abgelehnt mit Hinweis auf die Größe |
| Zu wenig freier Platz | Anfrage wird abgelehnt, ohne zu schreiben |
| Verbindung bricht ab | unvollständige Datei wird verworfen |
| Kennung unbekannt | Wiedergabe wird abgelehnt |
| Falscher Aufruf | Anfrage wird abgelehnt |

---

## Teil VII — Der Empfänger auf dem Fire TV Stick

### VII.1 Gestalt des Geräts

Der Stick läuft auf einer älteren Android-Fassung und einer 32-Bit-CPU. Die
Anwendung verzichtet deshalb auf Bestandteile, die neuere Systeme voraussetzen,
und auf mitgelieferte Maschinenteile fremder Herkunft.

### VII.2 Dienst

Ein Hintergrunddienst hält den Empfang bereit. Er

- öffnet den Netzanschluss auf einem festen Anschluss und weicht auf die
  folgenden Anschlüsse aus, wenn dieser belegt ist,
- meldet den Dienst im lokalen Netz an, damit Sender ihn finden können,
- zeigt eine dauerhafte Benachrichtigung, an der man erkennt, dass er läuft,
- wiederholt den Versuch, wenn der Anschluss verloren geht.

Kommt ein Auftrag an, wird die Wiedergabe gestartet; der Dienst bleibt bestehen.

### VII.3 Wiedergabe

Die Wiedergabe läuft in einer eigenen Ansicht, die den Bildschirm füllt und das
Display wach hält. Bilder werden aus der abgelegten Datei gelesen und
bildschirmfüllend gezeigt; Videos laufen mit Ton. Ein Titel wird kurz eingeblendet.
Ein Auftrag zum Beenden schließt die Ansicht.

Jeder Auftrag trägt eine laufende Nummer. Ein Auftrag, der durch einen neueren
überholt wurde, wird nicht mehr ausgeführt — so kann ein verspäteter Auftrag die
Wiedergabe nicht mehr verändern.

### VII.4 Start nach dem Neustart

Ein Empfänger für Systemmeldungen horcht auf das Ereignis „System gestartet“ und
auf die Entsprechungen für Geräte, die nur aus dem Ruhezustand aufwachen. Bei
diesem Ereignis startet er den Dienst. Auf dem geprüften Gerät war der Dienst
nach einem Neustart von selbst wieder erreichbar.

Grenze: Wurde die Anwendung vom Benutzer ausdrücklich beendet, kann sie sich nicht
selbst wieder starten. Dann muss sie am Fernseher einmal geöffnet werden. Ein
Sender kann sie nicht aufwecken, weil zum Aufwecken eine Verbindung nötig wäre,
die nur ein laufender Dienst annehmen kann.

### VII.5 Anzeige am Fernseher

Der Bildschirm des Empfängers nennt Gerätename, Adresse mit Anschluss und den
Zustand (bereit, lädt, spielt, Fehler). Er weist darauf hin, dass der Dienst
laufen muss und dass ohne Sperre jedes Gerät im eigenen Netz senden darf.

---

## Teil VIII — Steuerwerkzeug auf dem Rechner

Für den Fall, dass Medien auf dem Rechner liegen, gibt es ein Werkzeug, das
denselben Weg benutzt wie das Telefon: aufbereiten, übertragen, abspielen.

    BEFEHLE
      koppeln      Adresse und Anschluss des Empfängers merken
      abspielen    eine Datei übertragen und abspielen
      ordner       alle Medien eines Ordners der Reihe nach abspielen,
                   wahlweise in Wiederholung und mit festem Takt
      zustand      fragen, was gerade läuft
      beenden      Wiedergabe stoppen

Das Werkzeug hält die Datei nicht vollständig im Speicher, sondern schickt sie in
Blöcken. Bei großen Dateien zeigt es den Fortschritt.

---

## Teil IX — Abläufe im Zusammenhang

### IX.1 Ein Foto an den Fernseher

    NUTZER öffnet ein Foto
      Anwendung zeigt das Foto
      wenn ein TV-Ziel gemerkt ist:
        Anwendung überträgt das Foto (Aufbereitung, Datei senden, Wiedergabe anstoßen)
      sonst: nichts weiter

### IX.2 Weiterblättern

    NUTZER wischt
      Anwendung blättert
      Auslöser für Gleichschritt wird gesetzt
      nach kurzer Ruhepause: aktuelle Seite übertragen, sofern nicht schon geschehen

### IX.3 Schnelles Durchblättern

    NUTZER wischt mehrfach kurz hintereinander
      jeder Wisch setzt den Auslöser neu
      die Ruhepause beginnt jeweils von vorn
      erst die stehengebliebene Seite wird übertragen
      Zwischenseiten werden nicht übertragen

### IX.4 Diashow

    NUTZER startet die Diashow
      jede Taktzeit: nächste Seite, Übertragung
      läuft eine Übertragung noch, setzt der Takt aus
      Ende: Nutzer stoppt, oder Anwendung geht in den Hintergrund

### IX.5 Ausfall des Empfängers

    Sender überträgt, Empfänger antwortet nicht
      Sender meldet: Empfänger antwortet nicht, läuft die Anwendung am Fernseher
      beim nächsten Wischen wird es erneut versucht
      die Meldung erscheint nur einmal, danach bleibt es still

### IX.6 Neustart des Empfängers
    Fernseher startet neu
      System meldet den Start
      Empfänger startet seinen Dienst
      Dienst meldet sich im Netz an
      Sender findet ihn über die Erkennung — oder benutzt das gemerkte Ziel
      Übertragung funktioniert wie zuvor

### IX.7 Hineinzoomen

    NUTZER zoomt in ein Foto
      Anwendung vergrößert die Ansicht am Telefon
      während der Geste wird nichts gesendet
      nach dem Ende der Geste, kurze Ruhepause:
        sichtbaren Ausschnitt übertragen
      Fernseher zeigt denselben Ausschnitt
    NUTZER zoomt zurück auf die volle Ansicht
      Anwendung überträgt wieder das ganze Bild

---

## Teil X — Aufbereitung der Bilder

### X.1 Zweck

Der Fernseher braucht keine Kameraauflösung. Übertragen wird eine Fassung, deren
längere Kante 1920 Bildpunkte nicht überschreitet. Das spart Zeit und Speicher
und ändert am Bild nichts, was man am Fernseher sähe.

### X.2 Regeln

    BEREITE BILD AUF (Element)
      wenn das Element ein Video ist:
        liefere das Original (keine Umwandlung)
      lies die Abmessungen, ohne das Bild zu laden
      wenn die Abmessungen nicht lesbar sind:
        liefere „nicht darstellbar“
      wenn das Bild ein Rohformat ist:
        wandle es in jedem Fall um
      sonst wenn die längere Kante höchstens 1920 ist:
        liefere das Original unverändert
      lade das Bild in einer Stufe, die für 1920 ausreicht
      wenn das Laden scheitert:
        liefere „nicht darstellbar“ oder, bei Speichermangel, das Original
      richte das Bild nach seiner Ausrichtungsangabe aus
      verkleinere auf die längere Kante 1920, Seitenverhältnis bleibt
      gib frei, was nicht mehr gebraucht wird
      schreibe das Ergebnis als Bild mit hoher Qualität
      liefere die erzeugten Daten und den neuen Typ

### X.3 Rohformate

Aufnahmen im Rohformat sind sehr groß. Ihr eingebettetes Vorschaubild genügt für
den Fernseher. Deshalb werden sie immer umgewandelt, auch wenn die Vorschau
bereits klein ist — sonst ginge die große Datei über die Leitung.

### X.4 Grenzen

- Videos werden nicht umgewandelt.
- Bilder, die sich nicht laden lassen, werden nicht übertragen; der Sender meldet
  das einmal und fährt mit der nächsten Seite fort.
- Bei Speichermangel fällt der Sender auf das Original zurück, statt abzubrechen.

### X.5 Ausschnitt (Zoom)

Zeigt der Betrachter nur einen Teil des Bildes, wird dieser Teil übertragen — nicht
das ganze Bild mit der Bitte, es zu vergrößern. Der Ausschnitt wird als Anteil des
Bildes angegeben, damit die Rechnung unabhängig von der Fenstergröße bleibt.

    BEREITE AUSSCHNITT AUF (Element, links, oben, rechts, unten)
      lade das Bild in einer Stufe, die für den Ausschnitt ausreicht
      wenn das Bild kleiner ist als der gewünschte Ausschnitt: nimm das ganze Bild
      schneide den Anteil aus
      verkleinere auf die längere Kante 1920, Seitenverhältnis bleibt
      schreibe das Ergebnis als Bild mit hoher Qualität
      liefere die erzeugten Daten

Zielgröße ist der Ausschnitt, nicht das ganze Bild: Ein kleiner Ausschnitt aus
einem großen Foto soll am Fernseher scharf sein. Reicht die Auflösung des
Originals nicht, wird nicht künstlich vergrößert.

---

## Teil XI — Meldungen und ihr Sinn

| Lage | Meldung an den Nutzer |
|---|---|
| Ziel nicht erreichbar | Empfänger antwortet nicht, läuft die Anwendung am Fernseher |
| Übertragung zu groß | Übertragung fehlgeschlagen, zu groß |
| Netzgrenze beim Casten | Geräte liegen in verschiedenen Netzen, WLAN des Fernsehnetzes benutzen |
| Kein Gerät gefunden | Suche liefert nichts, gespeichertes Ziel wird angeboten |
| Bild nicht darstellbar | Dieses Bild kann der Fernseher nicht anzeigen (einmal je Sitzung) |
| Kopplung nicht nötig | entfällt, seit die Sperre abgeschaltet ist |

---

## Teil XII — Grenzen und Annahmen

1. **Netz:** Der Fernseher ist vom Telefon erreichbar, umgekehrt nicht. Alles ist
   auf diese Richtung ausgelegt.
2. **Erkennung:** Die Diensterkennung ist unzuverlässig über die Netzgrenze. Das
   gemerkte Ziel ist der verlässliche Weg.
3. **Cast-Bilder:** höchstens 1280 auf 720 Bildpunkte, unabhängig von der
   Aufbereitung.
4. **Videos:** keine Umwandlung; was der Empfänger nicht beherrscht, wird nicht
   abgespielt.
5. **Kein Spiegeln:** Weder das Cast-Protokoll noch die eigene Lösung spiegeln den
   Bildschirm. Miracast ist auf dem Telefon nicht vorhanden und lässt sich nicht
   nachrüsten.
6. **Zugang:** Ohne Sperre darf jedes Gerät im Netz senden. Nur in vertrauenswürdigen
   Netzen verwenden.
7. **Aufwecken:** Ein Sender kann einen beendeten Empfänger nicht starten.

---

## Teil XIII — Prüfungen

Diese Fälle wurden am Gerät geprüft und sollen nach Änderungen erneut geprüft
werden.

| Prüfung | Erwartung |
|---|---|
| Betrachter öffnen | Fernseher zeigt dasselbe Bild wie das Telefon |
| einmal wischen | Fernseher folgt auf dieselbe Seite |
| dreimal schnell wischen | Fernseher steht auf der stehengebliebenen Seite, keine Zwischenbilder |
| Diashow | Telefon und Fernseher zeigen zum selben Takt dieselbe Seite |
| Zoom | nach dem Zoomen zeigt der Fernseher denselben Ausschnitt; nach dem Herauszoomen wieder das ganze Bild |
| Zwei-Finger-Zoom | Maßstab folgt dem Fingerabstand; Verschieben im Zoom bewegt das Bild, Blättern setzt erst am Rand ein |
| großes Foto | übertragene Datei hat höchstens 1920 Bildpunkte auf der längeren Kante |
| kleines Foto | unverändert übertragen |
| Rohformat | als gewöhnliches Bild übertragen, deutlich kleiner als das Original |
| Empfänger ohne Sperre | Übertragung ohne Merkmal wird angenommen |
| Neustart des Fernsehers | Dienst ist danach von selbst erreichbar |
| Netzgrenze | Casten meldet den Netzhinweis, statt stumm zu scheitern |

---

## Anhang — Wortliste für die Umsetzung

- **Ruhepause:** kurze Wartezeit nach dem letzten Auslöser, bevor übertragen wird.
- **Merker gegen Doppelsendung:** Kennung der zuletzt übertragenen Seite.
- **Laufende Nummer:** Zähler, der überholte Aufträge ungültig macht.
- **Zwischenspeicher:** Ordner des Empfängers für übertragene Dateien.
- **Aufbereitung:** Verkleinern und Umwandeln vor der Übertragung.
- **Gemerkter Dienst:** der zuletzt benutzte Empfänger samt Adresse und Anschluss.

---

## Lizenz

Dieses Dokument steht unter der **GNU General Public License, Version 3**
(GPL-3.0). Es darf geteilt und bearbeitet werden, solange Bearbeitungen unter
derselben Lizenz weitergegeben werden und die Quelle genannt wird. Der
vollständige Lizenztext liegt im selben Verzeichnis als `LICENSE` bei.
Lizenztext im Netz: https://www.gnu.org/licenses/gpl-3.0.html
