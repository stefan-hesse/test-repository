# Avatour User and Best Practices Guide

## 1. Für alle Avatour-Nutzer {#for-all-avatour-users}

Wenn Sie Avatour noch nicht kennen, bieten die folgenden Ressourcen eine hilfreiche Einführung in die Plattform und ihre Funktionen:

1. [Video „So funktioniert Avatour“](https://avatour.com/how-it-works)  
Ein kurzer Überblick über die wichtigsten Funktionen von Avatour und darüber, wie die Plattform eine immersive Zusammenarbeit aus der Ferne ermöglicht.
2. [FAQs](https://avatour.com/faqs)  
Antworten auf häufig gestellte Fragen.
3. [Glossar](https://avatour.com/glossary)  
Definitionen wichtiger, häufig verwendeter Avatour-Begriffe und -Konzepte.
4. Website  
Werfen Sie insbesondere einen Blick auf die [Avatour-Funktionen](https://avatour.com/features) sowie auf die entsprechenden Abschnitte zu Anwendungsfällen und Branchen, um zu erfahren, wie Avatour Ihre spezifischen Anforderungen unterstützen kann.

> **360°- und 2D-Videos:** Avatour ist für 360°-Videos konzipiert, unterstützt jedoch auch 2D-Videos in vollem Umfang – sowohl live als auch aufgezeichnet. Sie können Meetings mit einer Standardkamera wie beispielsweise einem Smartphone durchführen, 2D-Videos von jeder beliebigen Kamera hochladen und die Funktionen für Zusammenarbeit und KI damit nutzen. Nur wenige Funktionen, die spezifisch für 360°-Videos sind, wie beispielsweise Point-of-View-Anzeigen (POV), gelten nicht für 2D-Videos.

## 2. Avatour-Benutzertypen  {#avatour-user-types}

### 2.1 Teilnehmer an Besprechungen (kein Konto erforderlich)
Benutzer können an der Besprechung teilnehmen, ohne sich für ein Avatour-Konto zu registrieren. Ausnahme: Wenn der Gastgeber in den Besprechungseinstellungen die Option „Authentifizierung erforderlich“ aktiviert hat (siehe auch 4.2.1 Einstellungen für Arbeitsbereiche und Besprechungen) – beispielsweise, um nur internen Mitarbeitern die Teilnahme über Single Sign-On (SSO) zu ermöglichen –, wird in der Kalendereinladung darauf hingewiesen, dass sich die Teilnehmer zur Authentifizierung anmelden müssen.

Benutzer nehmen wie folgt an der Besprechung teil:

- Sie erhalten vom Gastgeber einen Besprechungslink.
- Sie geben ein Besprechungskennwort ein, falls der Gastgeber eines aktiviert hat.
- Teilnehmer können auch ohne Avatour-Konto teilnehmen, es sei denn, das Meeting ist eingeschränkt und erfordert eine Anmeldung zur Authentifizierung.

#### 2.1.1 Teilnehmer 

- Kann teilnehmen und uneingeschränkt interagieren (Webcam, Mikrofon, Chat und Präsentationsfunktionen).
- Maximal 20 interaktive Teilnehmer pro Besprechung.

#### 2.1.2 Zuschauer

- Kann die Besprechung verfolgen und ausschließlich über den Chat teilnehmen.
- Kann kein Video teilen, kein Mikrofon verwenden, keine Präsentationen halten, keine Assets abspielen/anhalten und keine Schnappschüsse aufnehmen.
- Maximal 10 Zuschauer pro Meeting.
- Zusammen mit den Teilnehmern kann ein Meeting bis zu 30 Teilnehmer umfassen.
- Zuschauer benötigen einen Meeting-Link für Zuschauer (siehe auch 4.2.1 Einstellungen für Arbeitsbereiche und Meetings)

### 2.2 Registrierte Benutzer

Registrierte Benutzer verfügen über ein Avatour-Konto. Konten werden auf eine der folgenden Weisen angelegt:

- **Vom Administrator eingeladen:** Während des Onboardings richtet Avatour einen **dedizierten Tenant** für die Organisation ein und erstellt ein oder mehrere **Administratorkonten**. Administratoren können dann **Benutzer** innerhalb der Organisation **einladen** und ihnen **Gruppen** zuweisen, die ihre Rolle auf der Plattform definieren (Gast, Host oder Administrator). Eingeladene Benutzer erhalten einen **Anmeldelink**, über den sie die Kontoeinrichtung abschließen und ein Passwort festlegen können.  
- **Vom Host eingeladen:** Hosts können Benutzer als **Mitarbeiter mit Bearbeitungsrechten** zu einem Workspace hinzufügen. Dies verbraucht eine **Host-Lizenz** und stellt sicher, dass der Benutzer Zugriff auf Host-Ebene hat.  
- **Automatische SSO-Bereitstellung (nur Enterprise-/Business-Stufe):** Konten können automatisch vom IdP erstellt werden. Standardmäßig werden über SSO bereitgestellte Konten der **Gastgruppe** hinzugefügt, sofern dies nicht über **SAML-Gruppenzuordnungen** überschrieben wird. Administratoren können auch bei aktiviertem SSO weiterhin Benutzer einladen und ihnen direkt eine Gruppenmitgliedschaft zuweisen.

**Zusammenfassung:**  

Registrierte Benutzer und ihre Gruppenmitgliedschaft können auf verschiedene Arten verwaltet werden:

- **Verwaltung durch Administratoren:** Ein Administrator in der Avatour-Konsole kann Benutzer anlegen und ihnen Gruppen zuweisen, die ihre Plattformrolle definieren (Gast, Host oder Administrator).  
- **SSO-Bereitstellung:** Für Kunden der Enterprise- oder Business-Stufe mit aktiviertem SSO kann der IdP automatisch Konten bereitstellen und Gruppenmitgliedschaften zuweisen, wodurch die Plattformrolle des Benutzers definiert wird.  
- **Von Hosts eingeladene Benutzer:** Hosts können andere Benutzer als „Editor“-Mitarbeiter zu bestimmten Arbeitsbereichen einladen. Die Zuweisung der Rolle „Editor“-Mitarbeiter verbraucht eine Host-Lizenz.

**Empfohlene Vorgehensweise (Enterprise-Kunden):**  
Für Organisationen, die mit einer großen Anzahl von Benutzern rechnen, die Zugriff auf Avatour benötigen, wird empfohlen, **Single Sign-On (SSO) zu integrieren** und Benutzer sowie Gruppenmitgliedschaften über den **IdP** zu verwalten. Dieser Ansatz optimiert die Kontoeinrichtung, die Gruppenzuordnung und die Lizenzverwaltung, reduziert den Verwaltungsaufwand und gewährleistet eine einheitliche Zugriffskontrolle.

#### 2.2.1 Gastbenutzer

- Werden der **Gastgruppe** hinzugefügt.  
- Können **Assets** in Arbeitsbereichen **anzeigen**, in denen sie als **Mitwirkende mit Betrachterrechten** hinzugefügt wurden.  
- Können keine Arbeitsbereiche erstellen, keine Besprechungen veranstalten und keine Inhalte hochladen.  
- Über SSO bereitgestellte Gastkonten **authentifizieren sich über den IdP**; ein von Avatour verwaltetes Passwort ist nicht erforderlich.

---

#### 2.2.2 Lizenzierte Benutzer (Zugriff auf die Webkonsole)

##### Host-Benutzer (Gruppe: Host)

- Können Arbeitsbereiche erstellen/verwalten, Mitwirkende in einen Arbeitsbereich einladen, **Live-Meetings veranstalten** und **Schnellaufnahmen** hochladen.  
- Haben Zugriff auf das **Host-Dashboard** und die **Avatour 360° Camera App** auf unterstützten 360°-Kameras.  
- Kann die **Avatour Camera Control App** für iOS und Android nutzen, um eine Pano X V2 fernzusteuern oder mit einer Insta360 Aufnahmen zu machen und hochzuladen (siehe Abschnitt 5.4).  

##### Admin-Benutzer (Gruppe: Admin)

- Umfasst alle Host-Funktionen sowie die vollständige Kontoverwaltung.

**Zu den zusätzlichen Admin-Rechten gehören:**

**Kontoverwaltung**  

- Neue Benutzer anlegen und diesen Gruppen zuweisen.
- Passwörter zurücksetzen, wenn die Verwaltung über Avatour erfolgt (gilt nicht, wenn SSO aktiviert ist). 
- Gastbenutzer zu Hosts hochstufen.  
- Benutzer deaktivieren (Admin-Konten müssen vor dem Löschen zunächst in Host-Konten umgewandelt werden).  
- Assets beim Löschen von einem Host-Benutzer auf einen anderen übertragen.

**Einstellungen**  

- Konfigurieren Sie **unternehmensweite Sicherheitseinstellungen** für Assets, Arbeitsbereiche und Meetings, die auf der Plattform gehostet werden (z. B. ob ein Host anwesend sein muss, um ein Meeting zu starten, oder ob Gesichter in allen auf die Plattform hochgeladenen Videos unkenntlich gemacht werden sollen).  
- **KI-Funktionen** oder **Aufzeichnung** aktivieren oder deaktivieren.  
- Das Unternehmensbranding plattformweit einheitlich anwenden, wenn eine **benutzerdefinierte Domain** konfiguriert ist.
  

**Assets & Analysen** 
 
- Alle von beliebigen Benutzern in der Organisation hochgeladenen Assets anzeigen.  
- Überprüfen Sie die Plattformnutzung in der gesamten Organisation.

---

#### 2.2.3 Berechtigungen für Mitwirkende in Arbeitsbereichen

Arbeitsbereichsberechtigungen legen fest, was ein Benutzer **innerhalb eines bestimmten Arbeitsbereichs** tun darf. Diese sind unabhängig von der Gruppenmitgliedschaft auf Plattformebene (Gast, Gastgeber, Administrator).

- **Mitarbeiter mit Editor-Berechtigung:** Benutzer mit dieser Berechtigung können:
    - Assets verwalten (hochladen, entfernen, Gesichter unkenntlich machen, Zusammenfassungen erstellen)  
    - Meeting-Einstellungen verwalten (Aufzeichnung aktivieren/deaktivieren, Teilnehmer zulassen oder entfernen) 
 - Live-Meetings planen und leiten 
 - Berichte auf Basis vordefinierter Vorlagen erstellen 
 - Mitwirkende zum Arbeitsbereich hinzufügen oder daraus entfernen  

- **Mitwirkender als Betrachter:** Benutzer mit dieser Berechtigung haben Lesezugriff auf die Assets des Arbeitsbereichs. Sie **können keine Assets bearbeiten, keine Besprechungen verwalten und keine Mitwirkenden verwalten**, aber sie **können Notizen zu Assets erstellen**. 
  
## 3. Für Teilnehmer an Remote-Besprechungen und Besucher des Arbeitsbereichs {#for-remote-meeting-participants-and-workspace-visitors}

Avatour bietet Nutzern zwei Hauptmöglichkeiten zur Zusammenarbeit:

- **An einem Avatour-Meeting teilnehmen (synchrone Zusammenarbeit):**  
  Möglicherweise erhalten Sie eine **Kalendereinladung** zur Teilnahme an einem Avatour-Meeting. Während des Meetings können die Teilnehmer eine **Live-Besichtigung vor Ort** durchführen oder gemeinsam und synchron Objekte begutachten.

- **Einen Arbeitsbereich besuchen (asynchrone Zusammenarbeit):**  
  Möglicherweise werden Sie auch als **Mitarbeiter in einen Arbeitsbereich** eingeladen, um Objekte **asynchron** (nach Ihrem eigenen Zeitplan) zu begutachten.

### 3.1 So nehmen Sie an einem Avatour-Meeting teil und besuchen einen Avatour-Arbeitsbereich {#how-to-join-an-avatour-meeting-and-visit-an-avatour-workspace}
#### 3.1.1 Jedes Gerät mit „Flachbildschirm“ und Webbrowser {#any-flat-screen}
Sie können über einen Webbrowser von **jedem Desktop- oder Laptop-Computer, Smartphone oder Tablet** aus an einem Avatour-Meeting teilnehmen.  

##### An einem Avatour-Meeting teilnehmen

> **Hinweis:** Um an einem Avatour-Meeting teilzunehmen, müssen Sie **die Mikrofonberechtigungen erteilen**. Bitte akzeptieren Sie alle Berechtigungsabfragen Ihres Browsers.

1. **Über eine Kalendereinladung (empfohlen):** 
 - In der Regel erhalten Sie eine **Kalendereinladung** mit einem **Direktlink zur Teilnahme** (zum Beispiel: `https://avatour.live/join?s=xxxxx`).  
    - Wenn Sie auf den Link klicken, wird der **5-stellige Meeting-Code** automatisch ausgefüllt und Sie werden zum Meeting weitergeleitet.
    - **Authentifizierung erforderlich:** Einige Meetings sind auf registrierte Nutzer beschränkt. In diesem Fall wird in der Einladung darauf hingewiesen, dass Sie sich **anmelden müssen, um am Meeting teilzunehmen**.  
    - **Passwortgeschützte Besprechungen:** Für manche Besprechungen ist möglicherweise ein Passwort erforderlich. In diesem Fall enthält die Einladung das Passwort, das Sie eingeben müssen, um teilzunehmen.

2. **Über den Besprechungscode:**  
    - Wenn der Gastgeber einen **5-stelligen Meeting-Code** separat mitteilt, gehen Sie zu [https://avatour.live/join](https://avatour.live/join), geben Sie Ihren **Namen** und den **Meeting-Code** ein und nehmen Sie am Meeting teil.  
    - Wenn die Besprechung **passwortgeschützt** ist, geben Sie das vom Gastgeber bereitgestellte Passwort ein. 
 - Wenn für die Besprechung eine **Authentifizierung** erforderlich ist, müssen Sie sich vor der Teilnahme **mit Ihrem Avatour-Konto anmelden**.

> **Tipp 1:** Wenn Ihre Kamera oder Ihr Mikrofon nicht funktioniert, werden diese möglicherweise von einer anderen Anwendung (z. B. Microsoft Teams oder Zoom) verwendet. Schließen Sie alle Apps, die möglicherweise Ihre Kamera oder Ihr Mikrofon nutzen, verlassen Sie dann die Avatour-Besprechung und treten Sie erneut bei.  

> **Tipp 2:** Wenn Sie der Besprechung immer noch nicht beitreten können, führen Sie diesen Test durch: [https://avatour.live/test](https://avatour.live/test).  
> Der Test kann feststellen, ob Ihre **Unternehmensfirewall oder Ihr Netzwerk** den Zugriff blockiert, und liefert Informationen, die Ihnen als Grundlage für Gespräche mit Ihrem IT-Team dienen.  

> **Tipp 3:** Sie benötigen keine App, um an einem Avatour-Meeting teilzunehmen – nehmen Sie stattdessen über Ihren Webbrowser teil. Die **Avatour Camera Control App** für iOS und Android ist für Kameraleute gedacht: Verwenden Sie sie, um eine Pano X V2 fernzusteuern oder um mit einer Insta360 Aufnahmen zu machen und hochzuladen (siehe Abschnitt 5.4).

##### Einen Avatour-Arbeitsbereich besuchen (ohne an einem Avatour-Meeting teilzunehmen)

Sie können auf folgende Weise auf einen Arbeitsbereich zugreifen:

- **Öffentlicher Arbeitsbereich:**  
  Wenn der Arbeitsbereich öffentlich ist, kann der Link direkt aufgerufen werden – eine Anmeldung ist nicht erforderlich.

- **Eingeschränkter Arbeitsbereich:**  
  Wenn der Arbeitsbereich eingeschränkt ist, müssen Sie als **Mitarbeiter** mit den Berechtigungen **Editor** oder **Betrachter** hinzugefügt werden.

    1. Wenn Sie als Mitwirkender hinzugefügt wurden, erhalten Sie eine **E-Mail-Benachrichtigung** mit einem Link zum Arbeitsbereich.
    2. Klicken Sie auf den Link in der E-Mail, um den Arbeitsbereich zu öffnen. Falls Sie noch nicht angemeldet sind, werden Sie aufgefordert, sich **anzumelden oder die Registrierung abzuschließen**.
    3. Sobald Sie angemeldet sind, öffnet sich der Arbeitsbereich automatisch.

  Alternativ können Sie sich unter [https://avatour.live/login](https://avatour.live/login) anmelden und über Ihre **Liste der Arbeitsbereiche** auf den Arbeitsbereich zugreifen.

#### 3.1.2 VR-Headset {#vr-headset}
Sie können mit einer Reihe kompatibler Meta- und Pico-Headsets an einem Meeting teilnehmen und einen Workspace besuchen. Gehen Sie dazu wie folgt vor: 

1. Installieren Sie unsere Avatour-App aus Ihrem jeweiligen VR-Store: [So installieren Sie die Avatour-VR-App](https://avatour.com/support/which-vr-headsets-can-i-use-with-avatour)
2. Starten Sie unsere App und geben Sie den Meeting-Code ein oder wählen Sie einen Workspace aus, um an einem Meeting teilzunehmen. Weitere Informationen zur Verwendung unserer VR-App finden Sie in unserem Knowledge-Base-Artikel [hier](https://avatour.com/support/what-features-are-available-to-vr-guests).

### 3.2 Tools für die Zusammenarbeit in Meetings und Arbeitsbereichen {#meeting-tools}

Avatour ermöglicht die Zusammenarbeit in zwei Hauptkontexten:

1. **Meetings (synchron):** Arbeiten Sie in Echtzeit mit anderen Teilnehmern zusammen, beispielsweise bei Live-Standortbesichtigungen oder der gemeinsamen Sichtung aufgezeichneter Inhalte.  
2. **Arbeitsbereiche (asynchron):** Sehen Sie sich Inhalte an und interagieren Sie mit ihnen nach Ihrem eigenen Zeitplan – rund um die Uhr.

Die **Tools für die Zusammenarbeit sind in Meetings und Arbeitsbereichen weitgehend ähnlich**, wobei es aufgrund des synchronen bzw. asynchronen Kontexts einige Unterschiede gibt.

#### 3.2.1 Aufbau der Benutzeroberfläche

Die Avatour-Benutzeroberfläche gliedert sich in drei Hauptbereiche:

- **Linkes Fenster** – Arbeitsbereich-Assets und unterstützende Tools  
- **Mittlerer Arbeitsbereich** – Hauptanzeigebereich für Live-Video, Assets und das Arbeitsbereich-Dashboard  
- **Rechter Bereich** – Kontextbezogene Informationen wie Teilnehmer, Besprechungen oder Chat  

Die meisten Interaktionen werden über das **untere Menü** initiiert.  
Ein Klick auf eine Menüoption öffnet ein **Seitenpanel** auf der linken oder rechten Seite des Bildschirms, während die **zentrale Arbeitsfläche** der primäre Anzeigebereich bleibt.

---
#### 3.2.2 Beispiel für die Ansicht in einem Avatour-Meeting

Hier ist ein Beispiel für eine Ansicht in einem Avatour-Meeting:

![Avatour-Meeting-Benutzeroberfläche mit Asset-Panel, leerem Arbeitsbereich und Teilnehmer-Panel](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-assets-blank-participants.png)  
*Avatour-Meeting mit Asset-Panel (links), Arbeitsfläche (Mitte) und Teilnehmer-Panel (rechts)*

---

#### 3.2.3 Beispiel für die Arbeitsbereichsansicht

Hier ist ein Beispiel für eine Arbeitsbereichsansicht:

![Avatour-Arbeitsbereich mit Asset-Panel, leerer Arbeitsfläche und Meeting-Panel](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-assets-blank-meetings.png)  
*Avatour-Arbeitsbereich mit Asset-Panel (links), Arbeitsfläche (Mitte) und Besprechungsbereich (rechts)*

---

#### 3.2.4 Übersicht über das untere Menü

Das untere Menü bietet Zugriff auf die wichtigsten Steuerelemente und Bereiche der Benutzeroberfläche:

**Unteres Menü im Meeting**  

![Unteres Menü im Avatour-Meeting](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-bottom-menu.png)  
*Unteres Menü im Avatour-Meeting*

- **Assets** – Zeigen Sie Dateien im Arbeitsbereich an, darunter aufgezeichnete Videos, Bilder, Screenshots und PDFs. 
- **Chat** – Senden Sie Nachrichten an alle Meeting-Teilnehmer.  
- **Kamera** – Schalten Sie Ihre Webcam ein oder aus.  
- **Mikrofon** – Stummschalten oder Stummschaltung aufheben.  
- **Präsentieren** – Präsentieren Sie ein Dokument, Ihren Desktop oder das Webcam-Bild (siehe Abschnitt „Präsentieren“ weiter unten).  
- **Host-Tools** (nur für Gastgeber): 
 - **Fokus sperren** – Sperren Sie die Ansicht für alle Teilnehmer.  
    - **Alle stummschalten** – Alle Teilnehmer stummschalten.  
- **Vollbild aktivieren** – Den Meeting-Tab im Vollbildmodus anzeigen.  
- **Meeting verlassen** – Das Meeting verlassen.  
- **Aufzeichnung starten** – Mit dieser Schaltfläche können Sie die Aufzeichnung während eines Meetings manuell starten und stoppen. Alternativ können Besprechungen automatisch aufgezeichnet werden, wenn in den Arbeitsbereichseinstellungen die Option **„Aufzeichnung automatisch starten“** aktiviert ist. In beiden Fällen werden die Aufzeichnungen in den Assets des Arbeitsbereichs gespeichert.
- **Karte** – Öffnen oder schließen Sie das Kartenfenster, um die Kamerabewegung für Assets mit GPS-Tracking anzuzeigen. Durch Klicken auf einen Ort springen Sie zum genauen Punkt im Video. Die Karte wird während der Videowiedergabe in Echtzeit aktualisiert. Auch Notizen werden auf der Karte angezeigt.
- **Teilnehmer** – Öffnen oder schließen Sie das Teilnehmerfenster.  
- **Besprechungsinfo** – Zeigen Sie den Besprechungscode und den Besprechungslink an und greifen Sie auf entsprechende Tutorials zu.  

![Avatour-Besprechungsinformationen](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-info-side-pane.png)  
*Seitenbereich „Avatour-Besprechungsinformationen“*

- **Einstellungen** – Passen Sie die Sprach-, Audio- und Videoeinstellungen an. Bei Live-360°-Videokonferenzen können Sie mit **Bitrate anzeigen** die Verbindungsstatistiken überwachen.

> Tipp: Senden Sie den Meeting-Link oder fügen Sie ihn einem Kalendereintrag hinzu, um Teilnehmer einzuladen.

---

##### Menü „Präsentieren“

Mit der Option **Präsentieren** im unteren Menü des Meetings können Sie Inhalte für alle Teilnehmer freigeben.

- **Kamera** – Geben Sie die Kamera Ihres Geräts (Laptop, Smartphone usw.) frei. Dies kann auch während eines Live-360°-Videomeetings genutzt werden, um eine zweite Ansicht für Nahaufnahmen oder bestimmte Details einzublenden. Beim Freigeben einer Smartphone-Kamera (Vorder- oder Rückseite) können die Teilnehmer des Remote-Meetings den Zoom des Smartphones nutzen und die Taschenlampe ein- und ausschalten.
- **Desktop** – Geben Sie Ihren Desktop-Bildschirm für alle Teilnehmer frei.  
- **Asset** – Präsentieren Sie ein Asset aus dem Arbeitsbereich. Durch die Auswahl eines Assets wird die **Asset-Symbolleiste** geöffnet, die Wiedergabesteuerungen und Kollaborationswerkzeuge speziell für das präsentierte Asset bereitstellt.

##### Asset- und Live-360°-Symbolleisten in Meetings

Wenn Sie ein Asset in einem Meeting präsentieren, erscheint die **Asset-Symbolleiste** über der Arbeitsfläche. Hier sind die Werkzeuge und Menüpunkte, die bei der <u>Präsentation eines Assets in einem Meeting</u> verfügbar sind – von links nach rechts erklärt.

![Avatour-Menü bei der Präsentation eines Assets in einem Meeting](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting.png) *Avatour-Menü bei der Präsentation eines Assets in einem Meeting*

Wenn ein Live-360°-Video in ein Meeting gestreamt wird, wird dieses Menü am unteren Rand der Arbeitsfläche angezeigt.

<img src="https://res.cloudinary.com/avatour/image/upload/c_fill,g_auto,w_600,h_120/avatour-screenshot-live360video-menu-meeting_cguwzb.png" alt="Avatour-Menü mit Live-360°-Video in einem Meeting" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Avatour-Menü mit Live-360°-Video in einer Besprechung*

Hier finden Sie eine Beschreibung aller Elemente, die in den obenstehenden Menüs angezeigt werden.

- **Video-Zeitleiste / Fortschrittsbalken** – Zeigt den Videofortschritt mit Notizen und aus dem Audio extrahierten Schlüsselthemen an. Klicken Sie auf eine Notiz oder ein Thema, um zu diesem Moment zu springen und die Notiz zu öffnen. Enthält **Wiedergabe-/Pause-**-Steuerelemente.   
- **Schnappschuss** – Erfassen Sie ein 360°- oder 2D-Bild aus dem Asset oder einem Live-Stream. Während eines Live-360°-Videomeetings besteht die Möglichkeit, einen „SuperFreeze“-360°-Schnappschuss aufzunehmen. Dabei handelt es sich um einen Schnappschuss mit höherer Auflösung (6k), für den der Livestream für einige Sekunden angehalten wird, um die Kamera für die Aufnahme dieses Schnappschusses zu nutzen. Der Kameramann muss einem „SuperFreeze“-Schnappschuss ebenfalls zustimmen.  
- **Spotlight** – Hebt während Live-Sitzungen einen bestimmten Bereich für alle Teilnehmer hervor.  
- **Blickwinkel (POV) anzeigen/ausblenden** – Zeigen Sie an, wohin jeder Teilnehmer im 360°-Video blickt.  
- **Notizen** – Erstellen Sie Notizen, die an bestimmte Momente und Positionen in einem Asset oder während eines Live-Videostreams verankert sind. (Hinweis: In einem Live-Stream wird automatisch ein Asset = Schnappschuss erstellt, um die Notiz zu erfassen) 

>**Notizen** sind im Wesentlichen Gespräche, die eine Zusammenarbeit direkt in einem Asset ermöglichen und den vollständigen visuellen Kontext liefern. Jede Notiz hat einen Verfasser und kann kategorisiert (Beobachtung, Problem, Maßnahme, Empfehlung), nach Status (Offen → In Bearbeitung → Gelöst) nachverfolgt, einem Verantwortlichen zugewiesen und über direkte Links geteilt werden. Verfügt das Asset über einen GPS-Track, zeigen die Notizen zudem die GPS-Koordinaten an. Notizen können auch an eine andere Position verschoben werden (durch Ziehen des Notiz-Symbols) und in der Zeitleiste verschoben werden (vorwärts oder rückwärts in der Zeitleiste). Sie können einer Antwort in einer Notiz auch eine Datei anhängen. Notizen können (1) durch Klicken auf das Notizsymbol im Menü am unteren Bildschirmrand (der Cursor ändert sich und Sie können nun die Notiz im Objekt oder im Live-Stream erstellen) und (2) mithilfe von KI auf der Grundlage gesprochener Informationen in einem Objekt erstellt werden.

  ![Avatour-Notiz und Notizfilter](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-notes-and-filters.png) *Avatour-Notizen und Notizfilter*

>**KI-generierte Notizen: Sprachbefehle** – Diese werden bei der Aufnahme des Assets automatisch durch explizite Sprachbefehle wie „Notiz einfügen“, „Notiz machen“ oder „Notiz erstellen“ generiert. Diese Notizen erscheinen dann auf der Zeitachse und müssen vom Nutzer **positioniert und fertiggestellt** werden. Die KI hilft auch bei der Positionierung der Notiz, indem sie versucht, die erwähnten Objekte zu finden.

  ![Avatour-Notizen – durch Sprachbefehl generiert](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-notes-voice-command-generated.png) *Avatour-Notizen – durch Sprachbefehl generiert*

>**KI-generierte Notizen: Implizite verbale Hinweise** – Diese werden automatisch generiert, wenn die Aufzeichnung in der Audiospur des Videos Erwähnungen erkennt, die nach Themen klingen, die zur weiteren Bearbeitung erfasst werden müssen. KI-generierte Notizen müssen zunächst vom Notizbesitzer genehmigt werden (siehe Workspace-Dashboard unten). Nach der Freigabe ähneln sie den Sprachbefehlsnotizen, da sie auf der Zeitachse erscheinen und vom Benutzer **positioniert und fertiggestellt** werden müssen. Die KI hilft auch bei der Positionierung der Notiz, indem sie versucht, das erwähnte Objektzu finden.

- **Notizen- und Zusammenfassungsbereich** – Öffnet einen Seitenbereich, in dem alle Notizen, Schlüsselthemen und eine Zusammenfassung für das Asset angezeigt werden. Ein Klick auf einen Eintrag führt Sie zu diesem Moment im Video.  

  ![Avatour-Asset-Zusammenfassung](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-exec-summary.png) *Avatour-Zusammenfassung bei der Präsentation eines Assets in einer Besprechung*

  ![Avatour-Themen](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-topics.png) *Avatour-Themen bei der Präsentation eines Assets in einer Besprechung*

  Über das **Seitenpanel** können Sie **einen Asset-Bericht ausdrucken** oder **als TXT- oder CSV-Datei herunterladen**. Berichte können verschiedene Elemente enthalten, die Sie **vor dem Export auswählen** können. 

  ![Avatour-Menüs zum Drucken von Asset-Berichten](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-print-menus.png)  
    *Avatour-Menüs zum Drucken/Herunterladen von Asset-Berichten* 

 ![Avatour: Auswahl der Elemente für den Asset-Bericht](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-element-selection.png)  
    *Menü zur Elementauswahl im Avatour-Asset-Bericht*

- **Link teilen** – Einen Link zu einer bestimmten Notiz oder Szene im Asset teilen.  
- **Untertitel (CC)** – Während der Videowiedergabe eine Texttranskription auf dem Bildschirm anzeigen.

##### Asset-Symbolleiste (Arbeitsbereich)

Beim Anzeigen eines Assets in einem Arbeitsbereich ist die Symbolleiste ähnlich, jedoch für die individuelle Nutzung optimiert:

![Avatour-Menü bei der Präsentation eines Assets außerhalb eines Meetings, z. B. beim Besuch eines Arbeitsbereichs](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-workspace.png) *Avatour-Menü bei der Präsentation eines Assets in einem Arbeitsbereich*

- **Video-Zeitleiste / Fortschrittsbalken** – Zeigt den Videofortschritt mit Notizen und Schlüsselthemen an, die aus der Audiospur extrahiert wurden. Klicken Sie an eine beliebige Stelle auf der Zeitleiste, um im Video zu springen. Klicken Sie auf eine Notiz oder ein Thema, um zu diesem Moment zu springen und die Notiz zu öffnen. Enthält **Wiedergabe-/Pause-**-Steuerelemente.  
- **Schnappschuss, Notizen, Notizen- und Zusammenfassungsbereich, Link teilen, Untertitel**  
- Nicht verfügbar: **Spotlight, POV** (dafür sind Live-Teilnehmer erforderlich)  
- Zusätzliche Steuerelemente:
    - **10-Sekunden-Schritte** – Vorwärts/rückwärts springen 
 - **Wiedergabegeschwindigkeit** – Geschwindigkeit anpassen (0,5×–2×) 
 - **Video zuschneiden** – Anfang oder Ende des Videos zuschneiden


## 4. Für Host- und Admin-Benutzer – Avatour-Webkonsole {#for-host-and-admin-users-avatour-web-console}

Wenn Sie sich bei Ihrem Avatour-Benutzerkonto anmelden, gelangen Sie zur **Webkonsole**.  

### 4.1 Webkonsole – Übersicht Hauptmenü {#web-console-overview-main-menu}

Auf der linken Seite sehen Sie die folgenden Menüpunkte:

![Avatour-Webkonsole – Hauptmenü](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu.png) *Avatour-Webkonsole – Hauptmenü*

- **Arbeitsbereiche** – Organisieren Sie Ihre Inhalte effizient. Jeder Arbeitsbereich enthält **Assets**, **Mitarbeiter**, **Besprechungen** und **Einstellungen**.  
- **Assets** – Greifen Sie auf alle Ihre Assets (Videos, Bilder, PDFs) zu und verwalten Sie diese. Administratoren können alle Assets des Kontos einsehen, und freigegebene Assets sind für alle Benutzer sichtbar.  
- **Profil** – Verwalten Sie Ihre Sprache, Ihr Passwort und die Zwei-Faktor-Authentifizierung (2FA).  
- **Analysen** – Verfolgen Sie Sitzungsaktivitäten, die Nutzung von Arbeitsbereichen und ROI-Kennzahlen.  
- **Einstellungen** *(nur für Administratoren)* – Konfigurieren Sie unternehmensweite Standardeinstellungen für Arbeitsbereiche, Besprechungen und Assets. Administratoren können außerdem das Branding (Logo, Farben, Hintergründe) anpassen.  
- **Konto** *(nur für Administratoren)* – Verwalten Sie registrierte Benutzer und 360°-Kameras.  
- **Geräteanmeldung** – Geben Sie den auf Ihrer 360°-Kamera angezeigten Code ein, um die Kamera mit Ihrem Konto zu koppeln. Siehe auch unten unter 5.3 „Konto“.
- **Tutorials** – Greifen Sie auf geführte Tutorials und dieses Benutzer- und Best-Practices-Handbuch zu. 
- **Abmelden** – Melden Sie sich von der Konsole ab.

> Abschnitte wie „Profil“, „Geräteanmeldung“, „Tutorials“ und „Abmelden“ sind selbsterklärend und weisen keine detaillierten Unterabschnitte auf.

---

### 4.2 Webkonsole – Details nach Menüpunkt (mit Bildern) {#web-console-details-by-menu-item}

#### 4.2.1 Arbeitsbereiche

Arbeitsbereiche sind flexible Organisationseinheiten, mit denen Sie Assets, Mitwirkende und Besprechungen an einem Ort verwalten können. Sie können einen neuen Arbeitsbereich über die Schaltfläche **Neuer Arbeitsbereich** in der oberen rechten Ecke erstellen.

![Avatour-Webkonsole – Hauptmenüpunkt „Arbeitsbereiche“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspaces.png) *Avatour-Webkonsole – Hauptmenüpunkt „Arbeitsbereiche“*

Klicken Sie auf das Glockensymbol, um eine Übersicht über die Aktivitäten im Arbeitsbereich der letzten 7 Tage anzuzeigen.

![Avatour-Webkonsole – Letzte Aktivitäten im Arbeitsbereich](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspace-recent-activities.png) *Letzte Aktivitäten im Arbeitsbereich*

Innerhalb eines Arbeitsbereichs:

![Avatour-Arbeitsbereich mit Asset-Bereich, Dashboard und Besprechungsbereich](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-dashboard.png) *Arbeitsbereich mit Assets (links), Arbeitsbereich-Dashboard (Mitte), Meetings (rechts)*

In der Mitte sehen Sie das Arbeitsbereichs-Dashboard, das Ihnen einen Überblick über alle Notizen in den diesem Arbeitsbereich zugewiesenen Assets bietet, mit mehreren Dropdown-Menüs zur Auswahl nach verschiedenen Notizenattributen. Hier können Sie auch die von der KI vorgeschlagenen Notizen akzeptieren oder löschen. Außerdem können Sie alle Notizen aus dieser Ansicht exportieren.

In den Menüs unten finden Sie:

- **Assets** – Verwalten Sie die diesem Arbeitsbereich zugewiesenen Dateien und fügen Sie neue hinzu.  
- **Mitarbeiter** – 
  Steuern Sie den Zugriff auf Arbeitsbereiche durch 
 - **Betrachter** – Kann Assets anzeigen. Bei einer Einladung wird bei Bedarf ein Gastbenutzer angelegt. 
 - **Bearbeiter** – Vollständige Kontrolle über den Arbeitsbereich, gleiche Rechte wie der Gastgeber. Bei einer Einladung wird der Benutzer bei Bedarf zum Gastgeber hochgestuft.  
> Mehrere Benutzer können gleichzeitig ohne Besprechung auf einen Arbeitsbereich zugreifen. Öffentliche Arbeitsbereiche und Zugriffseinstellungen für Besprechungen bieten alternative Zugriffsmöglichkeiten.  
- **Bericht** – Erstellen Sie mithilfe einer Inspektionsvorlage einen Bericht zu ausgewählten Assets des Arbeitsbereichs. Die Antworten werden von der KI auf Basis der Audiospuren in den ausgewählten Videos generiert und können bearbeitet werden.  

![Avatour-Arbeitsbereichsbericht und Objekt-Auswahl](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-selection-and-workspace-report.png) *Arbeitsbereichsbericht und Objekt-Auswahl*

- **Karte** – Zeigen Sie GPS-gestützte Standorte von Objekten auf einer Karte an, wie oben für Besprechungen beschrieben. 
- **Besprechungen** – Organisieren Sie Besprechungen im Arbeitsbereich mit den folgenden Optionen: 
 - **Besprechung starten** – Starten Sie eine Ad-hoc-Besprechung. Die Schaltfläche zeigt **An Besprechung teilnehmen** an, wenn bereits eine Besprechung läuft.
    - **Besprechungslink kopieren** – Kopieren Sie den Besprechungslink in Ihre interne Zwischenablage und fügen Sie ihn dort ein, wo er benötigt wird (z. B. in einer Einladung im Kalendersystem Ihrer Wahl oder in einer E-Mail).
    - **Mit externem Kalender einladen** – Verwenden Sie Microsoft Teams, Microsoft 365, Outlook, Google oder Apple Kalender, um Ihre Einladungen zu versenden.
    - **Hinzufügen** – Erstellen Sie eine Einladung mit Avatour. Änderungen am Kalendereintrag werden jedoch möglicherweise nicht korrekt aktualisiert. Es empfiehlt sich daher, die Einladung über die oben genannten Optionen **Besprechungslink kopieren** und **Mit externem Kalender einladen** zu versenden.
- **Einstellungen** – Konfigurieren Sie die Standardeinstellungen für den Arbeitsbereich und Besprechungen:

![Avatour-Einstellungen – Arbeitsbereichsansicht](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-settings.png) *Arbeitsbereichseinstellungen*

**Arbeitsbereichseinstellungen**

- **Berichtsvorlage** – Wählen Sie eine Inspektionsvorlage für KI-generierte Berichte aus. Diese können Sie im Konto hochladen (siehe unten).  
- **Benachrichtigungen aktivieren** – Tägliche E-Mail-Zusammenfassungen zu Statusänderungen bei Notizen.  

![E-Mail-Benachrichtigungen – Beispiel](https://res.cloudinary.com/avatour/image/upload/c_crop,h_600,w_600,x_170,y_60/avatour-screenshot-email-notification.png) *Beispiel für E-Mail-Benachrichtigungen*

- **Öffentlicher Arbeitsbereich** – Jeder, der über den Link verfügt, kann die Inhalte direkt einsehen.

**Besprechungseinstellungen**
  
* **Authentifizierung erforderlich** – Teilnehmer müssen sich anmelden.  
* **Gastzugang zulassen** – Nicht registrierten Nutzern wird das Anzeigen von Assets gestattet. 
* **Aufzeichnung automatisch starten / Manuell starten** – Wählen Sie aus, ob Besprechungen automatisch aufgezeichnet oder manuell gestartet werden sollen. 
* **Moderator erforderlich** – Der Moderator muss Teilnehmer zulassen; das Meeting endet, wenn der Moderator das Meeting verlässt.
* **Zugang für Zuschauer zulassen** – Teilnahme ohne Mikrofon oder Kamera; Kommunikation über den Chat. Bei Aktivierung wird ein Meeting-Link für Zuschauer angezeigt.
* **Passwortgeschützte Meetings** – Für die Teilnahme ist ein Passwort erforderlich.
* **Frage zu Reiseeinsparungen anzeigen** – Fragen Sie die Teilnehmer, ob das Meeting Reisekosten eingespart hat.

> Einstellungen können kombiniert werden (z. B. kein Gastgeber erforderlich, aber passwortgeschützt).

---

#### 4.2.2 Medien

Verwalten Sie alle 360°-/2D-Videos (MP4, MOV und Insta360 INSV), Bilder (PNG, JPEG/JPG, HEIC, GIF, BMP, TIFF und Insta360 INSP) sowie PDFs. Assets hoch- und herunterladen, Arbeitsbereichen zuweisen, für andere Benutzer freigeben, umbenennen, Berichte drucken/herunterladen, Gesichtsunschärfe aktivieren und KI-Zusammenfassungen erstellen. Insta360-Dateien werden automatisch in der Cloud zusammengefügt und können auch direkt über die Avatour Camera Control App hochgeladen werden (siehe Abschnitt 5.4.4).

![Avatour-Webkonsole – Hauptmenüpunkt „Assets“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets.png) *Hauptmenüpunkt „Assets“*

Sie können auch den HTML-Code generieren, um eine öffentliche Einbettung eines Assets zu ermöglichen, z. B. auf Ihrer Website. Aktivieren Sie einfach das Kontrollkästchen „Öffentliche Einbettung aktivieren“ und klicken Sie anschließend auf „Speichern“, um den Code zu erhalten.

![Avatour-Webkonsole – Hauptmenüpunkt „Assets“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets-embed-code.png) *Hauptmenüpunkt „Assets“*

#### 4.2.3 Einstellungen

Admin-Benutzer haben Zugriff auf dieses Menü, um **die Einstellungen für die gesamte Avatour-Plattform für ALLE Arbeitsbereiche zentral zu verwalten. Änderungen an diesen Einstellungen werden ab dem Zeitpunkt der Änderung wirksam (z. B. für neu erstellte Arbeitsbereiche, nicht jedoch für bestehende)**. Jede Einstellung kann aktiviert oder deaktiviert werden, um als Standardeinstellung für die gesamte Plattform festzulegen. Jede Einstellung kann zudem gesperrt werden, was bedeutet, dass die Standardeinstellung von anderen Nutzern der Plattform nicht geändert werden kann. Wir bieten außerdem benutzerdefinierte Domains und individuelles Branding an.

![Avatour-Webkonsole – Hauptmenüpunkt „Einstellungen“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-1-of-2?_v_2026-10-31.png)

![Avatour-Webkonsole – Hauptmenüpunkt „Einstellungen“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-2-of-2.png) *Abschnitt „Einstellungen“*

#### 4.2.4 Konto

Hier können Sie Details zu Ihrem Konto einsehen und registrierte Benutzerkonten (Host, Admin, Gast) verwalten, einschließlich deren Zugriff auf den Arbeitsbereich, sowie Prüfvorlagen hochladen, um Arbeitsbereichsberichte zu erstellen (siehe oben).

![Avatour-Webkonsole – Hauptmenüpunkt „Konto“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-1-of-3.png) *Kontoübersicht – Obere Bereiche*

![Avatour-Webkonsole – Hauptmenüpunkt „Konto“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-2-of-3.png) *Kontoübersicht – Verwaltung der Arbeitsbereichszugriffe*

![Avatour-Webkonsole – Hauptmenüpunkt „Konto“](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-3-of-3.png) *Kontoübersicht – Untere Abschnitte*

#### 4.2.5 Analysen

Bietet Einblicke in Meetings, die Nutzung des Arbeitsbereichs und ROI-Kennzahlen.

![Avatour-Webkonsole – Hauptmenüpunkt „Analytik“ (1 von 3)](https://res.cloudinary.com/avatour/image/upload/v1794224327/avatour-screenshot-main-menu-analytics-1-of-3.png) *Analytik – Live-Meetings und Arbeitsbereichsaktivität*

![Avatour-Webkonsole – Hauptmenüpunkt „Analytik“ (2 von 3)](https://res.cloudinary.com/avatour/image/upload/v1794402103/avatour-screenshot-main-menu-analytics-2-of-3.png) *Aktivität im Arbeitsbereich und aufgerufene Assets*

![Avatour-Webkonsole – Hauptmenüpunkt „Analytics“ (3 von 3)](https://res.cloudinary.com/avatour/image/upload/v1794384113/avatour-screenshot-main-menu-analytics-3-of-3.png) *Einsparungen und Nutzung von Gerätelizenzen* 

## 5. Vor Ort – So verwenden Sie das Avatour-Komplettpaket {#onsite-how-to-use-the-avatour-turnkey-kit}

### 5.1 Erste Schritte
Hier finden Sie eine sehr umfassende Online-Anleitung für Ihre ersten Schritte mit dem Avatour Turnkey Kit: [Schnellstartanleitung – Avatour Turnkey Kit 3.1 (Einrichtung des Pilot PanoX V2)](https://avatour.com/quickstart-panox-v2)

Und hier ist auch das Bild mit den Anweisungen, das Sie auf der Innenseite des Deckels des 3.1-Kit-Koffers finden.
![Abbildung auf der Innenseite des Deckels des Avatour-Kit-Koffers](https://res.cloudinary.com/avatour/image/upload/avatour-turnkey-kit-3.1-inside-lid-picture.png) *Abbildung auf der Innenseite des Deckels des Avatour-Kit-Koffers* 

Befolgen Sie die Anleitung und die Anweisungen zum Auspacken, Zusammenbauen und Einschalten Ihrer Kamera.

---

### 5.2 Nützliche Tipps

#### Externer Akku – Längere Live-Meetings und verbesserte Wärmeableitung 

Der interne Akku der Kamera hält 30–45 Minuten. Wenn der Akku fast leer ist, wird eine Warnmeldung angezeigt. Mit einem externen Akku können Sie die Betriebszeit verlängern und sogar unbegrenzt nutzen, da Sie die Akkus während des Betriebs austauschen können.

- **Wenn Ihr Set einen Ulanzi-Akku enthält:** Befestigen Sie ihn zwischen dem Stativfuß und dem ausziehbaren Stab und schließen Sie den Akku dann über USB-C an die Kamera an.  

- **Wenn Ihr Set einen Telesin-Akustab enthält:** Befestigen Sie die Kamera direkt am ausziehbaren Telesin-Akustab und schließen Sie sie über USB-C an.  

Verwendung des externen Akkus:

1. Verlängert die Gesamtlaufzeit von 30–45 Minuten (nur Kamera-Akku) auf 2–3 Stunden.  
2. Verleiht dem Kameraaufbau zusätzliche Stabilität.  
3. Trägt dazu bei, eine mögliche Überhitzung zu verhindern.  

**Wichtige Hinweise:** 
> Wir empfehlen, den externen Akku von Anfang an zu verwenden, insbesondere bei Live-Meetings. 
> 
> Sie können jeden beliebigen externen Akku verwenden, aber die oben genannten Akku-Lösungen lassen sich gut mit der 360°-Kamera kombinieren. 
> 
> Sie können die 360°-Kamera auch direkt an das Stromnetz anschließen, dies schränkt jedoch die Mobilität ein.

#### Audio-Hinweise für Live-Meetings und Aufzeichnungen

- **Lauter Umgebung:** 
  Verwenden Sie die im Lieferumfang enthaltenen Shokz-Kopfhörer für eine klare Tonaufnahme. 
 - **Ein-/Ausschalten:** Halten Sie die Taste „+“ 3 Sekunden lang gedrückt (blaue LED = ein, rote LED = aus).  
    - **Bluetooth-Kopplungsmodus:** Halten Sie bei ausgeschaltetem Headset die Taste „+“ 5 Sekunden lang gedrückt (LED blinkt blau/rot). 
 - **Lautstärke:** Verwenden Sie die Tasten „+“ und „-“.  

- **Ruhigere Umgebungen / mehrere Teilnehmer in der Nähe der Kamera:** 
  Verwenden Sie den NoxGear-Aufstecklautsprecher. Er bietet zwar nicht die gleiche Klangqualität wie Konferenzlautsprecher (z. B. Jabra Speak), lässt sich aber einfach am Hemd befestigen und nimmt Stimmen in der Nähe effektiv auf. 
 - **Ein-/Ausschalten:** Halten Sie die Wiedergabe-/Pause-Taste 2 Sekunden lang gedrückt.  
    - **Bluetooth-Kopplungsmodus:** Wechselt beim Einschalten automatisch in den Kopplungsmodus (LED blinkt blau/rot; leuchtet blau, wenn die Kopplung hergestellt ist). 
 - **Lautstärke:** Verwenden Sie die Tasten „+“ und „-“.  

- **Verwendung eines eigenen Geräts:** Wenn Sie ein alternatives Gerät bevorzugen (z. B. einen Konferenzlautsprecher oder ein eigenes Headset), können Sie es über die Kamera koppeln: Einstellungen → Bluetooth.

**Wichtige Hinweise:** 
> Wenn ein Audiogerät erfolgreich verbunden wurde, hören Sie eine Bestätigungsmeldung und sehen im oberen Bereich des Kamerabildschirms ein Symbol für ein Audio-Headset.
> 
> Bleiben Sie unbedingt innerhalb der Reichweite der Bluetooth-Verbindung, da Sie sonst Gefahr laufen, die Audioverbindung zu verlieren. 

#### Konnektivität
**Bevor Sie beginnen:** Stellen Sie eine Internetverbindung her über:

- **Lokales WLAN** (bevorzugt)
- **Mobilfunknetz** (außerhalb der WLAN-Reichweite)

**Empfohlene Bandbreite:** 10 Mbit/s Upload/Download für vollständiges 360°-Streaming (~5 Mbit/s). Eine geringere Bandbreite (1–2 Mbit/s) funktioniert nur im Stillstand.

##### Netzwerkgeschwindigkeit testen
- **Test an einem Standort:** Verwende einen beliebigen Geschwindigkeitstest, den du normalerweise nutzt (z. B. [Speedtest](https://www.speedtest.net)), um sowohl die Upload- als auch die Download-Bandbreite zu überprüfen.   
- **Test beim Gehen durch den Standort:** Über die Kamera: Einstellungen → Netzwerk → Verbindungstest. Gehen Sie durch den gesamten Raum, um die Abdeckung und die Bandbreite zu überprüfen.

##### Lokales WLAN
- Für stabile Verbindungen dringend empfohlen.  
- Falls die IT-Abteilung eine Whitelist erfordert, finden Sie die MAC-Adresse hier: Einstellungen → Info → WLAN-Adresse.

##### Mobilfunknetz
**Option A: Im Kit enthaltener Hotspot & SIM-Karte**  

- Befestigen Sie den GlocalMe-Hotspot am Telesin-Akku-Stick (Magnet).  
- Dies gewährleistet, dass keine Störungen auftreten und die Verbindung aufrechterhalten bleibt, wenn Sie sich von der Kamera entfernen.  
- Fehlerbehebung:
    - Vergewissern Sie sich, dass die vorinstallierte SIM-Karte (nicht die Cloud-SIM) verwendet wird. 
 - Aktivieren Sie 5G im SIM-Karten-Manager.  
    - Überprüfen Sie den korrekten APN für Ihre Region ([APN-Einrichtungsanleitung](https://avatour.com/support/how-do-i-change-the-apn-on-my-glocalme-hotspot)).

**Option B: Persönlicher Hotspot / SIM-Karte**
- Verwenden Sie Ihr eigenes Smartphone oder einen dedizierten Hotspot.  

**Wichtige Hinweise:**  
> Halten Sie den Hotspot ausgeschaltet, solange eine WLAN-Verbindung besteht; aktivieren Sie ihn erst, wenn Sie sich außerhalb der Reichweite befinden. Das Betriebssystem der Kamera wechselt je nach Signalstärke dynamisch zwischen WLAN-Netzwerken und wechselt möglicherweise versehentlich zum Hotspot, selbst wenn WLAN verfügbar ist.

> Halten Sie den Hotspot stets in direkter  Sichtverbindung zur 360°-Kamera, legen Sie ihn z. B. nicht in die , da Ihr eigener Körper die Verbindung behindern würde.

> Mobilfunknetze können die Bandbreite unerwartet drosseln. Erkundigen Sie sich bei Ihrem Mobilfunkanbieter nach den Limits Ihres Datentarifs oder wenden Sie sich an den Avatour-Support, wenn Sie unseren Hotspot und unsere SIM-Karte nutzen.
 
> In manchen Fällen bieten 4G-/LTE-Netze möglicherweise ein besseres Signal als 5G-Netze. Testen Sie immer beide.

##### Situationen mit geringer Bandbreite
- Nehmen Sie Standortvideos vorab auf, um sie später abzuspielen ([Anleitung zur Aufnahme](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).  
- Geben Sie den Kamerastream eines Smartphones weiter, um Bereiche mit geringer Bandbreite (0,1–0,3 Mbit/s Upload) zu ergänzen.

##### Keine Verbindung
- Es können nur vorab aufgezeichnete Videos verwendet werden ([Anleitung zur Aufzeichnung](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).

#### Weitere Teilnehmer vor Ort – Bewährte Vorgehensweisen

Wenn mehrere Teilnehmer von demselben Standort wie die 360°-Kamera aus an einem Live-Avatour-Meeting teilnehmen, ist ein sorgfältiges Management von **Audio und Bandbreite** entscheidend:  

- Jedes vor Ort verbundene Smartphone, Tablet oder Laptop beansprucht Netzwerkbandbreite und kann die Übertragung der 360°-Kamera beeinträchtigen.  
- Mehrere Mikrofone und Lautsprecher im selben Raum können **Audio-Rückkopplungen** verursachen, was das Meeting-Erlebnis für alle Teilnehmer unangenehm macht.

Befolgen Sie zur Bewältigung dieser Herausforderungen die folgenden **Bewährten Vorgehensweisen**:

- **Verwenden Sie kabelgebundene oder kabellose Kopfhörer:** Vorzugsweise mit Geräuschunterdrückung, um Echo und Rückkopplungen zu vermeiden.  
- **Vor-Ort-Modus:** Nehmen Sie im Vor-Ort-Modus am Meeting teil, wenn Sie sich physisch in der Nähe der 360°-Kamera befinden, da dieser Modus für den Einsatz vor Ort optimiert ist:
    - Das Mikrofon und der Lautsprecher des Teilnehmers werden standardmäßig stummgeschaltet.
    - Das Kamerabild des Teilnehmers wird **nicht** übertragen.
    - Das Bild der 360°-Kamera wird im Browser des Teilnehmers **nicht** angezeigt.
    - Schont die Netzwerkbandbreite und stellt sicher, dass der 360°-Kamera die maximal verfügbare Upload-Bandbreite für den Live-Stream zur Verfügung steht.
    - Nützlich, wenn ein Nutzer bestimmte Details zeigen möchte; Sie **können Ihr Kamerabild zurücksenden**, um gezielte Ansichten zu ermöglichen.
- **Stummschaltung, wenn Sie nicht aktiv sprechen:** Verhindert unerwünschte akustische Rückkopplungen und Ablenkungen.
- **Wenn möglich, ein separates Netzwerk nutzen:** Verbinden Sie Ihr Smartphone mit einem anderen Netzwerk als dem der Kamera, um Interferenzen zu reduzieren.

Die Befolgung dieser Richtlinien gewährleistet eine reibungslose, qualitativ hochwertige Live-Tour sowohl für Teilnehmer vor Ort als auch für Remote-Teilnehmer.

### 5.3 Avatour 360° Camera App {#avatour-360-camera-app}

Die Avatour 360° Camera App läuft auf dem Pano X V2 selbst. Sie können die Kamera auch von Ihrem Smartphone aus mit der Avatour Camera Control App steuern (siehe Abschnitt 5.4.2) steuern, doch das Hochladen erfolgt weiterhin hier, in der Galerie der Kamera.

Hier sehen Sie (1) das Hauptmenü, (2) die Einstellungen und (3) die Netzwerkeinstellungen.

![Avatour 360° Camera App – Drei Menüs](https://res.cloudinary.com/avatour/image/upload/v1795447938/avatour-screenshot-cam-app-3-menu-screens.png) *Avatour 360° Camera App – 3 Menüs*

**Schnellaufnahme** – Für die bequeme Offline-Aufnahme von 360°-Videos auf die SD-Speicherkarte in der 360°-Kamera. – Eine ausführliche Beschreibung finden Sie unter [Wie nimmt man 360°-Videos mit der Avatour-App auf und lädt sie hoch?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app). Wir empfehlen die Verwendung eines externen Audiogeräts (über Bluetooth verbunden). Hinweis: Sie können den Aufnahmewinkel auch von 360° auf 270°, 180° sowie auf Standard-2D-Videos und -Bilder umstellen, z. B. um den Fokus anzupassen oder vertrauliche Bereiche auszublenden – wechseln Sie dazu einfach im QC-Bildschirm einmal den Modus in der unteren rechten Ecke (*dies ist jedoch nur möglich, wenn in den Einstellungen für „Quick Capture“ eine 4K-Auflösung ausgewählt wurde – siehe unten*)

**Live-Meeting** – Für Live-360°-Videokonferenzen. Sie sehen Ihre Arbeitsbereiche; wenn Sie auf einen davon klicken, wird der Live-Videostream von der 360°-Kamera gestartet. Bevor Sie mit Ihrer 360°-Kamera am Meeting teilnehmen können, müssen Sie ein Audiogerät über Bluetooth verbinden. Eine detaillierte Beschreibung finden Sie unter [So starten Sie ein Live-Capture-Meeting mit Ihrer Pilot-Kamera?](https://avatour.com/support/how-to-start-a-live-capture-meeting-with-your-pilot-camera)

Wenn Sie ein Live-Capture-Meeting mit Ihrer 360°-Kamera veranstalten, stehen Ihnen ähnliche Meeting-Tools zur Verfügung wie bei der Teilnahme am Meeting über einen Browser. Hier finden Sie eine Übersicht über die verschiedenen Bildschirme, auf die Sie während eines Live-Meetings zugreifen können. Wischen Sie einfach zur Seite, um die Ansichten zu wechseln.

![Avatour 360° Camera App – Drei Menüs](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-screens.png) *Avatour 360° Camera App – 5 Bildschirme während eines Live-Meetings*

Wenn du auf den Bildschirm tippst, erhältst du Zugriff auf einige Einstellungen, von denen die meisten bereits oben beschrieben wurden. Hier ist eine weitere Übersicht.

![Avatour 360° Camera App – Einstellungen während Live-Meetings](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-settings-screens.png) *Avatour 360° Camera App – Einstellungen während Live-Meetings*

Die Option „Bewegung optimieren“ ist vor allem für den Fall gedacht, dass Zuschauer VR-Headsets verwenden, um das potenzielle Risiko von Bewegungsübelkeit und Bildverwacklungen zu verringern. Die Richtungssperre und das Ändern des Videowinkels wurden oben beschrieben.

**Galerie** – Hier finden Sie alle Ihre 360°-Videos und -Bilder, die zum Hochladen in die Avatour-Webkonsole bereit sind – es sind keine zusätzlichen manuellen Schritte wie das Zusammenfügen oder die Konvertierung von Dateiformaten erforderlich. Sie können Assets in großen Mengen hochladen und löschen – tippen Sie dazu oben auf dem Bildschirm auf „Auswählen“. Vor dem Hochladen können Sie verschiedene Verarbeitungsschritte auswählen, wie z. B. „Gesichter unscharf machen“, eine „KI-Zusammenfassung“ erstellen und das Audiosignal mit „Sprachverbesserung“ optimieren. Sie können sogar einen Arbeitsbereich auswählen, dem das Asset zugeordnet werden soll – es befindet sich natürlich auch im allgemeinen Asset-Bereich der Webkonsole.

**Einstellungen** – In den Einstellungen stehen Ihnen folgende Optionen zur Verfügung:

- **Netzwerk**: Mit dieser Option können Sie das WLAN-Netzwerk ändern, mit dem die Kamera verbunden ist, oder einen Netzwerkverbindungstest durchführen, um Ihren Streaming-Durchsatz anzuzeigen.
- **Bluetooth-Audio**: Verbinden Sie hier beliebige Bluetooth-Audiogeräte für Live-Meetings (erforderlich) und Quick Capture (dringend empfohlen). Das integrierte Mikrofon und der Lautsprecher der Kamera sind nicht besonders leistungsstark.
- **Live-Aufnahme**: Passen Sie Ihre Live-Aufnahme-Einstellungen je nach verfügbarer Bandbreite, der VR-Empfindlichkeit des Gastes oder je nachdem, ob die Schutzlinsen Ihrer Kamera installiert sind, an:

    - **Zielbildrate (optional)**: Passen Sie die Bildrate für Ihr Live-Capture-Video zwischen 15 fps, 24 fps und 30 fps an. Höhere Bildraten sorgen für ein flüssigeres Video, erfordern jedoch mehr Upload-Bandbreite. Standard: 15 fps
    - **Zielbitrate**: Hiermit können Sie die maximale Streaming-Bitrate für Ihre Live-Aufnahme erhöhen oder verringern. Sie können Ihre Zielbitrate zwischen 1 Mbit/s und 10 Mbit/s einstellen. Höhere Bitraten führen zu einer höheren Videoauflösung, erfordern jedoch mehr Upload-Bandbreite. Standard: 5 Mbit/s
    - **Bewegung optimieren**: Diese Option verringert die Bildrate des Videos, wodurch die Upload-Bandbreite Ihres Netzwerks weniger belastet wird, und erhöht Ihre Streaming-Bitrate. Zudem hilft diese Option dabei, Bewegungsübelkeit bei VR-Teilnehmern zu reduzieren. Standard: Aus
    - **Richtungssperre**: Damit wird die 360°-Aufnahme „gesperrt“, unabhängig davon, wie Sie die 360°-Kamera bewegen. Wenn Sie möchten, dass sich das 360°-Video mit der Kamerabewegung mitbewegt – z. B. wenn Sie mit dem vorderen Objektiv auf etwas „zeigen“ möchten –, stellen Sie die Richtungssperre auf „Nein“. Dann verhält sich die Kamera wie eine herkömmliche Kamera, was für Führungen möglicherweise praktischer ist. Standard: Ja
    - **Anfängliche Ausrichtung**: Wenn Sie die Richtungssperre auf „Nein“ setzen, können Sie wählen, welches Objektiv (vorne oder hinten) die Anfangsausrichtung sein soll, wenn Sie das Live-Video starten. Standard: Blick auf den Bediener, da dies die natürlichste Art ist, ein Live-Meeting zu beginnen (= hinteres Objektiv). Bei „Schnellaufnahme“ ist dies anders (das vordere Objektiv ist standardmäßig die Anfangsausrichtung – siehe unten).

- **Schnellaufnahme**: Passen Sie Ihre Einstellungen für die Schnellaufnahme je nach Ihrer bevorzugten Videobildrate, der verfügbaren Bandbreite für das Hochladen von Videoaufnahmen und anderen Präferenzen an. Die oben erläuterten kartenbezogenen Funktionen (z. B. Kartenansicht, Notizen auf einer Karte) sind möglich, wenn ein GPS-Signal empfangen wird und die Standortfunktion in den nativen Kameraeinstellungen aktiviert ist (sollte standardmäßig der Fall sein). Das Standort-/GPS-Symbol in der oberen rechten Ecke des „Quick Capture“-Bildschirms sollte grün sein. Es kann einen Moment dauern, bis das GPS-Signal empfangen und die Verbindung hergestellt ist.
    - **Auflösung**: Hier können Sie die Auflösung ändern. *(Die 6k-Auflösungen sind experimentell und erfordern vor dem Hochladen in die Avatour-Webkonsole einen manuellen Stitching-Schritt in der Galerie.)*
 - **4k** - Dies ist die Standardauflösung und bietet ein gutes Gleichgewicht zwischen Videoqualität und Dateigröße.
 - **6k bei 30 fps** *(erfordert einen zusätzlichen Schritt zum Zusammenfügen in der Galerie)*
 - **6k bei 10 fps** *(erfordert einen zusätzlichen Schritt zum Zusammenfügen in der Galerie)* - Dies ist nützlich, wenn Sie die Dateigröße geringer halten möchten als bei 30 fps, sofern flüssige Bewegungen weniger wichtig sind.
 - Für andere Auflösungen können Sie auch die nativen Kamera-Apps verwenden, auch auf dem PanoX V2. Details finden Sie unter [Wie nimmt man 360°-Videos mit der Avatour-App auf und lädt sie hoch?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)
    - **Zielbildrate** *(nur für 4K-Auflösung verfügbar)* – Passen Sie die Bildrate für Ihre „Quick Capture“-Videoaufnahmen zwischen 15 fps, 24 fps und 30 fps an. Höhere Bildraten sorgen für ein flüssigeres Video, erhöhen jedoch die Dateigröße und die Upload-Dauer. Empfohlen: 30 fps
    - **Zielbitrate** *(nur bei 4K-Auflösung verfügbar)* Stellen Sie die Zielbitrate für „Quick Capture“-Uploads zwischen 5 Mbit/s und 20 Mbit/s ein. Niedrigere Bitraten erhöhen die Upload-Geschwindigkeit, verringern jedoch die Videoqualität. Empfohlen: 20 Mbit/s
    - **Ausrichtungssperre**: Wie oben unter „Live Capture“ beschrieben. Die Standard-Ausgangsausrichtung ist bei „Quick Capture“ immer die Frontlinse.

  > Weitere Hinweise zu den oben genannten Einstellungen und Videodateigrößen finden Sie in unserem [Avatour 360°-Videodateigrößenrechner](https://avatour.com/support/avatour-360deg-video-file-size-calculator) für weitere Hinweise zu den oben genannten Einstellungen und Videodateigrößen. Um zu verhindern, dass der Speicherplatz knapp wird, erscheint eine Warnmeldung, damit Sie die Aufnahme beenden und Speicherplatz freigeben können (z. B. durch Hochladen von Videos aus der Galerie in die Avatour-Webkonsole „Assets“).

- **Tutorial**: Rufen Sie das kurze Tutorial für Kameraleute auf.

- **Startbildschirm**: Hier können Sie Avatour als Standard-Startbildschirm festlegen, der beim Einschalten der Kamera angezeigt wird. (Hinweis: Bitte wählen Sie aus den angezeigten Optionen nur „Avatour“ oder „Launcher2“ aus).

![Avatour 360° Camera App – Kontoanmeldung](https://res.cloudinary.com/avatour/image/upload/v1795508708/avatour-screenshot-cam-app-3-startup-screens) *Avatour 360° Camera App – Start / Auswahl des Startbildschirms*

- **Info**: Hier können Sie die Seriennummer des Geräts und die Softwareversion einsehen. Hier können Sie auch nach Software-Updates suchen. Wenn ein Software-Update angefordert wird, genehmigen Sie das Update bitte in den Einstellungen.

**Konto / Anmelden** – Zum Anmelden mit Ihrem Avatour-Host- oder Admin-Konto. Wenn Sie abgemeldet sind, sind die Menüpunkte „Live-Meeting“ und „Anmelden“ ausgegraut. Klicken Sie auf „Anmelden“, um den 6-stelligen Code anzuzeigen, gehen Sie anschließend im Bereich „Gerät“ der Webkonsole auf Ihrem Laptop und geben Sie den Code dort ein (siehe auch oben „Geräteanmeldung“ in 4.1). Sie können den Barcode auch mit Ihrem Smartphone scannen, wodurch Sie zum Bereich „Gerät“ auf dem Smartphone gelangen, wo Sie den 6-stelligen Code ebenfalls eingeben können (vorausgesetzt, Sie sind auf Ihrem Smartphone angemeldet).

![Avatour 360° Camera App – Kontoanmeldung](https://res.cloudinary.com/avatour/image/upload/v1795448535/avatour-screenshot-cam-app-3-login-screens) *Avatour 360° Camera App – Kontoanmeldung*

**Freisprechfunktion** – Hier können Sie Ihr Smartphone über Bluetooth mit der 360°-Kamera verbinden, Schnellaufnahmen machen und ein Live-Meeting von Ihrem Smartphone aus starten bzw. beenden. Derzeit unterstützen wir für die Verbindungsseite (avatour.live/remote...) nur Chrome auf Android-Smartphones. Geben Sie die Kopplungs-PIN auf Ihrem Smartphone ein und klicken Sie auf „Verbinden“. Befolgen Sie die Anweisungen auf Ihrem Smartphone, um die Kamera zu koppeln. 

![Avatour 360° Camera App – Kontoanmeldung](https://res.cloudinary.com/avatour/image/upload/v1795452577/avatour-screenshot-cam-app-1-plus-3-handsfree-screens.png) *Avatour 360° Camera App – Freisprech-Bildschirme auf Kamera und Smartphone*

Nachdem Sie die 360°-Kamera erfolgreich mit Ihrem Smartphone gekoppelt haben, sehen Sie die beiden oben rechts abgebildeten Bildschirme auf Ihrem Smartphone, über die Sie die Schnellaufnahme nutzen und ein Live-Meeting von Ihrem Smartphone aus starten bzw. beenden können.

Dies ist für Anwendungsfälle gedacht, in denen Sie z.g. die 360°-Kamera ferngesteuert bedienen möchten, wenn sie an einem Helm befestigt ist. Zu den verschiedenen Befestigungsmöglichkeiten siehe auch [Welche Befestigungsmöglichkeiten gibt es für die 360°-Kamera?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)

> **Tipp:** Sie können die Avatour Camera Control App für iOS und Android auch als Fernbedienung für die Pano X V2 verwenden (siehe Abschnitt 5.4.2).

### 5.4 Avatour Camera Control App (iOS und Android) {#avatour-camera-control-app}
 
Die Avatour Camera Control App verbindet Ihr Smartphone oder Tablet mit einer 360°-Kamera. Die verfügbaren Funktionen hängen von der jeweiligen Kamera ab:
 
|  | Pano X V2 | Insta360 X4, X4 Air, X5, X6 |
| --- | --- | --- |
| Zweck der App | Fernsteuerung (freihändig) | Schnelle Aufnahme und Upload |
| Schnelle Aufnahme | Videoaufnahmen starten und stoppen | Fotos und Videos |
| Live-Meetings | Live-Meetings starten und beenden | Nicht verfügbar |
| Hochladen auf Avatour | Über die **Galerie** in der Avatour 360° Camera App auf der Kamera selbst (siehe Abschnitt 5.3) | Über die Avatour Camera Control App (siehe Abschnitt 5.4.4) |
| Verbindung zu Ihrem Smartphone | Bluetooth | Über Bluetooth die Kamera suchen, dann über das WLAN der Kamera |

#### 5.4.1 Erste Schritte {#camera-control-app-getting-started}
 
**Sie benötigen:**
 
- Ein Avatour-Konto
- Ein Smartphone oder Tablet, auf dem die Avatour Camera Control App installiert ist
- Eine unterstützte 360°-Kamera: Pano X V2 oder Insta360 X4, X4 Air, X5 oder X6
 
**Anmelden:**
 
1. Öffnen Sie die App und geben Sie Ihre Avatour-E-Mail-Adresse und Ihr Passwort ein.
2. Falls eine Zwei-Faktor-Authentifizierung (2FA) erforderlich ist, geben Sie den 6-stelligen Code aus Ihrer Authentifizierungs-App ein.
 
**Der Startbildschirm enthält drei Kacheln:**
 
- **Kamera:** Steuern Sie eine Pano X V2 aus der Ferne oder verbinden Sie eine Insta360 für die Schnellaufnahme. Die Kachel zeigt an, ob eine Kamera verbunden ist.
- **Galerie:** Anzeigen, Umbenennen, Hochladen und Löschen von Dateien von Ihrer Insta360 oder Ihrem Smartphone (siehe Abschnitt 5.4.4).
- **Konto:** Sehen Sie Ihren Namen, Ihre E-Mail-Adresse, Ihr Unternehmen, Ihre Mitgliedschaftsstufe und die App-Version ein oder melden Sie sich ab.
 
![Avatour Camera Control App – Startbildschirm, Kameraauswahl, Galerie und Konto](https://res.cloudinary.com/avatour/image/upload/v1798818759/avatour-screenshot-mobile-app-home-camera-gallery-and-account-screens_cydlnn.png) *Von links: der Startbildschirm, der Bildschirm zur Kameraauswahl, die Galerie und der Bildschirm „Konto“*

#### 5.4.2 Pano X V2: Fernbedienung für schnelle Aufnahmen und Live-Meetings {#camera-control-app-pano-x-v2}
 
Mit einer Pano X V2 fungiert Ihr Smartphone als Fernbedienung für die Kamera – beispielsweise, wenn die Kamera an einem Helm oder einem Stativ befestigt ist (siehe [Welche Befestigungsmöglichkeiten gibt es für die 360°-Kamera?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)). Sie können Videoaufnahmen im Schnellmodus starten und stoppen sowie Live-Meetings beginnen und beenden. Das Aufnehmen von Fotos über die App wird in einer späteren Version folgen.
 
> **Wichtig:** Ihre Aufnahmen bleiben auf der Kamera gespeichert. Laden Sie sie über die **Galerie** in der Avatour 360° Camera App auf die Kamera selbst hoch (siehe Abschnitt 5.3).
 
**Pano X V2 verbinden**

Die App verbindet sich über Bluetooth mit der Pano X V2. Schalten Sie Bluetooth auf Ihrem Smartphone ein und halten Sie sich in einem Umkreis von wenigen Metern um die Kamera auf.

1. Schalten Sie die Kamera ein.
2. Tippen Sie in der App auf **Kamera** und anschließend auf **Pano X V2**.
3. Tippen Sie auf **QR-Code scannen** und scannen Sie den auf der Kamera angezeigten QR-Code oder geben Sie die 6-stellige PIN ein und tippen Sie auf **Verbinden**.
 
Wenn die Kamera verbunden ist, wird kurz eine Detailkarte angezeigt. Sie zeigt den Gerätenamen und die ID, den Akkustand sowie das verbundene Audiogerät an. Um die Karte erneut anzuzeigen, tippen Sie auf das Kamerasymbol. Um die Verbindung zu beenden, tippe auf der Karte auf **Trennen**.
 
**Aufnehmen (Schnellaufnahme)**
 
1. Tippe auf **AUFNAHME**.
2. Wählen Sie einen Objektivmodus: **360**, **270**, **180** oder **2D**. Mit den engeren Modi können Sie sich auf einen Bereich konzentrieren oder vertrauliche Bereiche aus dem Bild heraushalten. Sie funktionieren nur, wenn die Auflösung für die Schnellaufnahme an der Kamera auf **4k** eingestellt ist (siehe Abschnitt 5.3).
3. Tippen Sie auf die Aufnahmetaste. Ein Timer zeigt an, wie lange Sie bereits aufnehmen. Um das Mikrofon des Headsets stummzuschalten oder die Stummschaltung aufzuheben, tippen Sie auf das Bluetooth-Symbol.
4. Um die Aufnahme zu beenden, tippen Sie erneut auf die Taste. Die Meldung **„Datei in Galerie gespeichert“** bestätigt, dass die Aufnahme in der Galerie der Kamera gespeichert wurde.
 
![Avatour Camera Control App – Pano X V2 koppeln und „Quick Capture“](https://res.cloudinary.com/avatour/image/upload/v1798818779/avatour-screenshot-mobile-app-pano-x-v2-pairing-and-quick-capture_z9ipx0.png) *Von links: Kopplung des Pano X V2, die Detailkarte nach erfolgreicher Verbindung, Auswahl des Objektivmodus und eine laufende Aufnahme*
 
**Live-Meeting veranstalten**

Bevor Sie beginnen, stellen Sie sicher, dass:

- die Kamera bei Ihrem Avatour-Konto angemeldet ist (siehe Abschnitt 5.3, Konto / Anmeldung)
- ein Bluetooth-Headset oder -Lautsprecher mit der Kamera verbunden ist (siehe Abschnitt 5.2, Hinweise zur Audioübertragung)
- Sie den Meeting-Code des Arbeitsbereichs haben, in den Sie streamen möchten
 
1. Tippen Sie auf **LIVE**.
2. Geben Sie den 5-stelligen Meeting-Code des Arbeitsbereichs ein, in den Sie streamen möchten. Sie finden ihn im Meeting-Link (`https://avatour.live/join?s=xxxxx`) oder unter **Meeting-Info** im Meeting (siehe Abschnitt 3.2.4).
3. Tippen Sie auf **Besprechung starten**. Während die Besprechung läuft, zeigt die App **Live-Besprechung** und den Namen des Arbeitsbereichs an.
4. Um die Besprechung zu beenden, tippen Sie auf **Besprechung beenden**. Die Meldung **Live-Besprechung beendet** bestätigt, dass die Besprechung beendet ist.
 
![Avatour Camera Control App – Pano X V2 Live-Meeting](https://res.cloudinary.com/Avatour/image/upload/v1798818799/Avatour-screenshot-mobile-app-pano-x-v2-live-meeting_fza7z8.png) *Von links: das Feld für den Besprechungscode, ein eingegebener Besprechungscode und startbereite Besprechung, eine laufende Live-Besprechung und die beendete Besprechung*

> **Hinweis:** Wenn eine Besprechung nicht gestartet werden kann, zeigt die App eine Meldung an, in der der Grund dafür erläutert wird.

#### 5.4.3 Insta360: Schnellaufnahme {#camera-control-app-insta360-quick-capture}
 
Mit einer Insta360 nehmen Sie über die App 360°-Fotos und -Videos auf und laden diese anschließend auf Avatour hoch (siehe Abschnitt 5.4.4). Live-Meetings sind mit Insta360-Kameras in der App nicht verfügbar.
 
**Bevor Sie beginnen**
 
> **Kameraeinstellungen:** Stellen Sie in der Insta360-App oder an der Kamera einen Videomodus von 4K, 5,7K, 5,7K+ oder höher ein. Verwenden Sie keine Loop-Modi, die eine Aufnahme in mehrere Segmente aufteilen.
 
- Laden Sie die Kamera auf und überprüfen Sie, ob eine Speicherkarte eingelegt ist.
- Wir empfehlen ein externes Mikrofon, insbesondere wenn Sie die **KI-Zusammenfassung** nutzen möchten. Klare Tonaufnahmen liefern bessere Ergebnisse (siehe Abschnitt 6.5).
 
**Insta360 verbinden**

Die App erkennt die Insta360 über Bluetooth und verbindet sich anschließend mit dem kamereneigenen WLAN. Schalte Bluetooth und WLAN auf deinem Smartphone ein. Solange dein Smartphone mit dem WLAN der Kamera verbunden ist, besteht keine Internetverbindung – die App fordert dich beim Hochladen auf, das Netzwerk zu wechseln (siehe Abschnitt 5.4.4).
 
1. Schalten Sie die Kamera ein und halten Sie sie in der Nähe Ihres Smartphones.
2. Tippen Sie in der App auf **Kamera** und anschließend auf **Insta360**.
3. Warten Sie, während die App das WLAN der Kamera startet und eine Verbindung herstellt. Sie müssen selbst keine WLAN-Einstellungen ändern.
 
Wenn die Kamera eine Verbindung herstellt, wird kurz eine Detailkarte angezeigt. Sie zeigt den Akkustand und den Ladezustand, den Speicherplatz auf der SD-Karte, das Modell, die Seriennummer und die Firmware an – überprüfe diese Angaben, bevor du eine längere Aufnahme startest. Um die Karte erneut anzuzeigen, tippe auf dem Aufnahme-Bildschirm auf das Kamerasymbol. Um die Verbindung zu beenden, tippe auf der Karte auf **Trennen**.
 
**Fotos und Videos aufnehmen**
 
1. Ziehe die Live-Vorschau mit dem Finger, um dich in 360° umzusehen.
2. Wähle **FOTO** oder **VIDEO**.
3. Tippe auf den Auslöser. Bei Videos zeigt ein Timer an, wie lange du bereits aufnimmst.
4. Um die Videoaufnahme zu beenden, tippe erneut auf den Auslöser.
 
Nach jedem Foto erscheint eine Bestätigung.
 
![Avatour Camera Control App – Insta360 Quick Capture](https://res.cloudinary.com/avatour/image/upload/v1798818740/avatour-screenshot-mobile-app-insta360-quick-capture_tgkbkk.png) *Von links: Verbindung mit dem Netzwerk der Kamera, die Detailkarte nach der Verbindung, die Live-Vorschau und eine laufende Aufnahme*
 
> **Hinweis:** Insta360-Aufnahmen erfolgen derzeit immer im vollen 360°-Modus. Engere Blickwinkel (270°, 180° oder 2D), wie sie bei der Pano X V2 möglich sind, stehen für Insta360-Kameras noch nicht zur Verfügung.
 
> **Tipp:** Die App warnt Sie, wenn die SD-Karte der Kamera zu mindestens 75 % voll ist. Laden Sie Ihre Dateien hoch und löschen Sie diejenigen, die Sie nicht mehr benötigen, bevor Sie fortfahren.

#### 5.4.4 Insta360: Galerie und Upload {#camera-control-app-insta360-gallery-and-upload}
 
Solange eine Insta360 verbunden ist, zeigt die **Galerie** die Dateien auf der SD-Karte der Kamera an. Du kannst auch Fotos und Videos aus der Galerie deines Smartphones hochladen: Tippe auf **Fotos und Videos von diesem Gerät einbeziehen**, wähle sie dann aus und lade sie auf die gleiche Weise hoch.
 
- **Einzelne Datei:** Tippen Sie darauf und wählen Sie dann **Hochladen** oder **Löschen**, oder tippen Sie auf das Stiftsymbol, um die Datei umzubenennen.
- **Mehrere Dateien:** Tippen Sie auf **Auswählen**, wählen Sie die Dateien aus und tippen Sie anschließend auf das Symbol zum Hochladen oder Löschen.
- **Liste aktualisieren:** Ziehen Sie nach unten.
 
> **Hinweis:** Durch das Umbenennen wird der Titel des Assets in Avatour festgelegt. Der ursprüngliche Dateiname bleibt unverändert.
 
> **Wichtig:** Mit **Löschen** wird die Datei von der Insta360 oder dem Smartphone entfernt, das Sie gerade anzeigen. Stellen Sie sicher, dass die Datei zuvor hochgeladen wurde.
 
**Nachdem Sie auf „Hochladen“ getippt haben:**
 
1. Wählen Sie Ihre Bearbeitungsoptionen aus. Welche Optionen angezeigt werden, hängt von den Einstellungen Ihrer Organisation ab.
    - **Gesichter unkenntlich machen** blendet Gesichter aus.
    - **Sprache verbessern** macht Stimmen in einem Video deutlicher.
    - **KI-Zusammenfassung** erstellt aus dem Audio eines Videos eine Zusammenfassung und hebt die wichtigsten Themen hervor.
2. Tippen Sie auf **Weiter** und fügen Sie die Dateien dann zu Arbeitsbereichen hinzu, deren Eigentümer Sie sind oder die Sie bearbeiten dürfen, oder überspringen Sie diesen Schritt.
3. Tippen Sie auf **Hochladen**. Wenn die App Sie auffordert, das Netzwerk zu wechseln, verbinden Sie sich mit einem WLAN-Netzwerk, über das Sie Avatour erreichen können, oder nutzen Sie mobile Daten.
4. Die App kopiert jede Datei von der Kamera auf Ihr Smartphone und lädt sie anschließend hoch. Lassen Sie die App geöffnet, bis bei jeder Datei ein Häkchen erscheint.
 
![Avatour Camera Control App – Insta360-Galerie und Upload](https://res.cloudinary.com/avatour/image/upload/v1798818819/avatour-screenshot-mobile-app-insta360-galerie-und-Upload_k9dghf.png) *Von links: Auswahl von Dateien in der Galerie, die Bearbeitungsoptionen, Hinzufügen der Dateien zu Arbeitsbereichen und eine Datei, die vor dem Upload von der Kamera kopiert wird*
 
> **Hinweis:** Nach einem erfolgreichen Upload wird die Kopie auf Ihrem Smartphone automatisch gelöscht. Das Original verbleibt auf der SD-Karte der Insta360, bis Sie es löschen.
 
> **Wichtig:** 360°-Dateien können sehr groß sein, verwenden Sie daher eine gute WLAN-Verbindung. Das Hochladen über LTE oder 5G kann Ihr Datenvolumen aufbrauchen.
 
> **Hinweis:** Insta360-Dateien (.insv und .insp) werden in der Cloud zusammengefügt und in der höchsten Auflösung exportiert. Sie finden sie anschließend unter **Assets** in der Webkonsole (siehe Abschnitt 4.2.2).

## 6. Empfehlungen zu bewährten Vorgehensweisen {#best-practice-advice}

### 6.1 Erste (informelle) Nutzung und Einarbeitung

Für Ihre ersten Schritte und zum Kennenlernen der Avatour-Webkonsole und des Avatour-Turnkey-Kits empfehlen wir folgende Vorgehensweise:

1. Nehmen Sie das Kit mit nach Hause und probieren Sie es gemeinsam mit Familie und Freunden über Ihre private Internetverbindung aus.
2. Nehmen Sie das Kit mit ins Büro und stellen Sie eine Verbindung zum Unternehmensnetzwerk her (hier können unternehmensspezifische Probleme auftreten, z. B. durch Unternehmensfirewalls – aber Sie wissen bereits aus Schritt 1, dass Avatour funktioniert, und dies ist ein Thema, das Ihr IT-Team mit Hilfe von Avatour klären kann).
3. Beginnen Sie damit, Avatour vor Ort (außerhalb Ihres Büros) an dem Tagungsort zu nutzen, zu dem Remote-Teilnehmer normalerweise anreisen müssten. Dabei könnten weitere Fragen zur Konnektivität auftauchen. Avatour hilft Ihnen dabei in Zusammenarbeit mit Ihrem IT-Team.
4. Beginnen Sie mit der Nutzung mit internen und externen Remote-Teilnehmern.

### 6.2 Vor einem 360°-Video-Live-Meeting

- Wir empfehlen, vor jeder Live-Tour – sofern es die Zeit erlaubt – eine aufgezeichnete 360°-Videotour durchzuführen, und zwar aus drei Gründen: (1) Um eine Ausweichlösung für die Live-Tour zu haben, (2) um Material zur Dokumentation und späteren Nachbereitung zu haben (zusätzlich zur aufgezeichneten Live-Tour) und (3) um mit dem Aufbau einer Bibliothek mit 360°-Videos all Ihrer Standorte zu beginnen, die für viele Anwendungsfälle hilfreich sein kann. 
- Laden Sie alle Komponenten des Sets mindestens 90 Minuten vor dem Live-Meeting auf. Wir empfehlen, alle Geräte kontinuierlich aufzuladen, wenn sie nicht in Gebrauch sind. So sind alle Geräte stets einsatzbereit, auch für ungeplante Ad-hoc-Meetings.
- Stellen Sie sicher, dass das Kit vollständig zusammengebaut ist (1. Stativfuß + 2. Ulanzi-Akku / Telesin-Verlängerungsstange + 3. 360°-Kamera).
- Vergewissern Sie sich, dass ein Workspace für die Durchführung eines Live-Meetings erstellt wurde und fügen Sie alle relevanten Assets hinzu.
- Laden Sie alle Teilnehmer über Ihren Arbeitsbereich zur Besprechung ein. Dadurch wird in den Kalendern aller Teilnehmer eine Einladung erstellt, die den Link zur Besprechung enthält.
- Koppeln und verbinden Sie Ihre Bluetooth-Kopfhörer oder den Lautsprecher, den Sie für Ihre Führung verwenden möchten, mit der Kamera.
- Alle Smartphone-Nutzer vor Ort sollten sich über ein anderes Netzwerk als das der Kamera verbinden. Dadurch wird die Belastung der Netzwerkbandbreite der Kamera verringert.
- Wenn Sie als Kameramann allein sind, nehmen Sie ein Smartphone mit, falls Sie die Smartphone-Kamera teilen und feine Details zeigen möchten.
- Vergewissern Sie sich, dass die 360°-Kamera eine Verbindung zu Ihrem lokalen WLAN herstellen kann.
- Planen Sie vor einem Avatour-Meeting die Route, die Sie durch die Einrichtung nehmen werden. Führen Sie ein Test-Avatour-Meeting mit der Kamera durch und überprüfen Sie, ob in allen Bereichen Bitraten von über 1 Mbit/s vorliegen. Dies können Sie auf dem Kamerabildschirm selbst ablesen oder als Remote-Teilnehmer, indem Sie in den Einstellungen die Option „Bitrate anzeigen“ aktivieren.
- Sollten Sie feststellen, dass in einigen Bereichen nur wenig oder gar keine Bandbreite zur Verfügung steht, sollten Sie am besten Fotos oder eine Aufzeichnung machen. Diese können dann während des Meetings den Remote-Teilnehmern zur Ansicht präsentiert werden. Befolgen Sie dazu die obige Anleitung, in der unsere „Quick Capture“-Funktion für die Offline-Aufzeichnung und das Hochladen von Videos/Bildern erläutert wird.
- Wenn Remote-Teilnehmer an der Besprechung teilnehmen, die Avatour noch nicht zuvor genutzt haben, geben Sie ihnen eine kurze Übersicht über die Plattform, ihre Funktionen (360°-Live-Video, Assets, Schnappschüsse, Anmerkungen, Spotlight) und die Besprechungstools.
- Sie können zunächst eine andere Videokonferenzlösung (z. B. Teams, Zoom, Google Meet) nutzen, sollten jedoch die andere Videokonferenzanwendung vollständig schließen, bevor Sie zu Avatour wechseln. In einigen Fällen priorisieren diese anderen Anwendungen das Mikrofon, die Lautsprecher oder die Webcam Ihres Geräts, wodurch diese für Avatour deaktiviert werden. Lassen Sie außerdem Avatour NICHT gleichzeitig mit einer anderen Videokonferenz laufen, da dies die verfügbare Bandbreite verringert.
- Wenn Sie die 360°-Kamera in einer Umgebung mit hohen Temperaturen einsetzen möchten, wird die Verwendung des Kühlmoduls empfohlen (nur Pilot Pano). Dies trägt dazu bei, das Risiko einer Überhitzung der Kamera und einer automatischen Abschaltung zu verringern.

### 6.3 Betrieb der Kamera vor Ort für ein 360°-Video-Live-Meeting

- Achten Sie beim Bedienen der Kamera darauf, **langsam zu gehen** und **häufig anzuhalten, um die Kamera auf ihrem Stativ abzustellen**. Dies trägt dazu bei, (1) die Videoqualität zu verbessern, da durch das Vermeiden unnötiger Kamerabewegungen weniger Videodaten erzeugt werden, und (2) mögliche Videoausfälle zu reduzieren, wenn die Netzwerkverbindung der Kamera zwischen WLAN-Zugangspunkten (APs) wechselt.
- Halten Sie die Kamera vor sich und über Augenhöhe. So können alle Remote-Teilnehmer den Großteil Ihrer Umgebung sehen.
- In Fällen, in denen die Kamera stabil stehen muss, verwenden Sie das Stativ und stellen Sie die Kamera auf die richtige Höhe ein, am besten auf Augenhöhe.
- Verbinden Sie die Kamera nach Möglichkeit immer mit Ihrem lokalen WLAN-Netzwerk. In Bereichen ohne WLAN-Zugang nutzen Sie den mitgelieferten oder Ihren eigenen Hotspot. Schalten Sie den Hotspot in Innenräumen immer aus, wenn er nicht genutzt wird, da sich die 360°-Kamera sonst mit dem Hotspot verbinden könnte, was in Innenräumen nicht erwünscht ist. Halten Sie den Hotspot immer in direkter Sichtlinie zur 360°-Kamera, stellen Sie ihn z. B. nicht in die Gesäßtasche Ihrer Hose, da Ihr eigener Körper sonst im Weg ist.
- Wenn die Bitrate der Kamera unter 2 Mbit/s fällt, gehen Sie langsamer oder bleiben Sie ganz stehen, bis sich das Signal wieder stabilisiert hat. Dies geschieht in der Regel, wenn Sie von einem WLAN-Zugangspunkt zu einem anderen wechseln. 
- Wenn Sie wissen, dass die Verbindung und die Videoqualität beim Wechsel zu einem bestimmten Ort abbrechen (Beispiel: beim Wechsel von einem Produktionsbereich in Innenräumen zu einem Außenbereich), informieren Sie die Remote-Teilnehmer im Voraus darüber.
- Wenn Sie etwas sehr detailliert oder mit kleiner Schrift zeigen müssen, können Sie mit der 360°-Kamera ganz nah herangehen; außerdem können Sie Ihr eigenes Smartphone oder das eines Teilnehmers vor Ort nutzen, um an der Besprechung teilzunehmen und die (Rück-)Kamera Ihres bzw. dessen Smartphones einzublenden.
- Wenn möglich, empfehlen wir, dass eine weitere Person vor Ort ist, um bei der oben beschriebenen Freigabe der Smartphone-Kamera zu helfen, da sich dies oft als hilfreich oder notwendig erweist.
- Idealerweise sollten Smartphone-Nutzer vor Ort der Besprechung (1) im Vor-Ort-Modus und (2) über ein anderes Netzwerk als das der Kamera beitreten, um der 360°-Kamera keine wichtige Upload-Bandbreite wegzunehmen.
- Alle Teilnehmer vor Ort, die über ihr Smartphone teilnehmen, sollten stummgeschaltet sein, sofern sie nicht gerade aktiv sprechen.

### 6.4 Bei der Bedienung der Kamera vor Ort für Schnellaufnahmen (Offline-360°-Videoaufzeichnung)

- Die oben genannten, nicht auf die Netzwerkverbindung bezogenen Hinweise gelten im Allgemeinen auch für Offline-Aufnahmen (z. B. langsam vorgehen).
- Verwenden Sie immer ein externes Bluetooth-Audio-Headset.
- Überprüfen Sie bei Bedarf, ob das GPS funktioniert.
- Antizipieren Sie, was die Zuschauer sehen möchten, z. B. Details: Gehen Sie mit der 360°-Kamera ganz nah heran und warten Sie einen Moment.
- Stellen Sie die Kamera ab und richten Sie sie auf Dinge, die Sie hervorheben möchten. Wenn Sie die Richtungssperre auf „Nein“ setzen, können Sie mit der 360°-Kamera sogar auf etwas zeigen (z. B. mit dem vorderen Objektiv).  
- Wenn Sie für einen KI-generierten Bericht aufnehmen, lesen Sie den nächsten Abschnitt.
- Nehmen Sie mit einer Insta360 auf? Verwenden Sie die Avatour Camera Control App zum Aufnehmen und Hochladen (siehe Abschnitte 5.4.3 und 5.4.4).

### 6.5 Optimale Ergebnisse mit KI-Berichten erzielen {#ai-best-practice}

Behalten Sie das Endergebnis im Blick: Ihren Bericht. Stellen Sie sich Ihren Rundgang als eine aus Audio- und Videomaterial bestehende Vorlage vor – je klarer und besser strukturiert diese ist, desto besser kann die KI Ihren **Asset-Bericht** (Zusammenfassung, Übersicht nach Standorten, Notizen, Themen, Transkription) und, falls Sie eine Inspektionsvorlage verwenden, Ihren **Arbeitsbereichsbericht** erstellen.

**Vor dem Rundgang**

- Verwenden Sie immer ein externes Bluetooth-Audiogerät – ein klares Audiosignal ist für die KI-Verarbeitung entscheidend.
- Planen Sie die Route, die Sie gehen möchten.
- Wenn Sie einen Arbeitsbereichsbericht wünschen, laden Sie Ihre **Inspektionsvorlage** (unter „Konto“) hoch und wählen Sie diese in den Arbeitsbereichseinstellungen als **Berichtsvorlage** aus. Machen Sie sich mit den Abschnitten und Fragen vertraut.

**Während des Rundgangs**

- Nennen Sie zu Beginn des Rundgangs allgemeine Informationen (z. B. Name des Standorts, Größe des Standorts, Datum der Begehung).
- Benennen Sie jeden Standortabschnitt (z. B. Raum, Bereich, Ebene), wenn Sie ihn betreten, und sagen Sie, wenn Sie ihn verlassen. Besuchen Sie einen Abschnitt nach dem anderen. Wenn Sie später zu einem Abschnitt zurückkehren, sagen Sie, dass Sie wieder dort sind – andernfalls könnte die KI Ihre Kommentare dem falschen Abschnitt zuordnen.
- Kommentieren Sie Dinge, während Sie sich im richtigen Bereich befinden und diese im Blickfeld sind, damit Ihre Kommentare zum richtigen Zeitpunkt in der Zeitleiste verankert werden – und, sofern die KI das Objekt erkennen kann, sogar an der richtigen Position im Video.
- Beschreiben Sie Probleme und erforderliche Maßnahmen klar und deutlich. Die KI erkennt solche Erwähnungen und erstellt daraus **KI-generierte Notizen (implizite verbale Belege)**.
- Benennen Sie das konkrete Objekt, das Sie kommentieren, während es im Bild zu sehen ist – die KI nutzt dies, um die Notiz an dieser Stelle im Video zu positionieren.
- Um sicherzustellen, dass an einer bestimmten Stelle eine Notiz erstellt wird, verwenden Sie einen Sprachbefehl („Notiz erstellen“, „Notiz machen“ oder „Notiz einfügen“), um eine **Sprachbefehlsnotiz** zu erstellen.
- Wenn Sie eine Inspektionsvorlage verwenden, beziehen Sie sich auf deren Abschnitte und Fragen und verwenden Sie dieselbe Terminologie, damit die KI Ihre Kommentare diesen zuordnen kann.
- Messungen können nicht direkt aus dem Video vorgenommen werden: Messen Sie mit einem geeigneten Gerät und lesen Sie die Werte laut vor, einschließlich der Einheiten.
- Sprechen Sie laut und deutlich, machen Sie zwischen den einzelnen Punkten kurze Pausen und vermeiden Sie Nebengespräche – alles, was gesagt wird, fließt in die Transkription ein.

**Nach dem Rundgang**

- Wählen Sie beim Hochladen aus der Galerie (in Pano X V2 oder in der Avatour Camera Control App) die Optionen **KI-Zusammenfassung** und **Sprachverbesserung** aus.
- Genehmigen Sie die von der KI generierten Notizen im **Workspace-Dashboard**, ordnen Sie sie anschließend an und finalisieren Sie sie zusammen mit Ihren Sprachbefehlsnotizen.
- Überprüfen Sie die Zusammenfassungen und den Workspace-Bericht und nehmen Sie bei Bedarf Änderungen vor. Die KI-Ergebnisse sind Entwürfe, die Sie überprüfen müssen.

Je mehr Unterstützung Sie der KI während des Rundgangs geben, desto weniger Bearbeitungsaufwand erfordert Ihr Abschlussbericht.



