<style>
  details {
    margin-bottom: 7px  ;
    bord.: lightgrey 1px solid;
    padding: 8px
  }
  summary {
    font-size: 20px
  }
  img {
    width: auto;
    height: auto;
  }

  code {
    background: #eeeeeeff 2px;
    padding: 2px 2px 2px 2px;
    border-radius: 6px
  }

  body {
    background: #ffffffff;
    color: #000000ff;
  }

  h1 {
    font-weight: bold;
    text-decoration: underline;
  }

  h2 {
    font-weight: bold;
    text-decoration: underline;
  }

  h3 {
    font-weight: bold;
    text-decoration: underline;
  }
  
  /* Zielvorgabe für alle Blockquotes */
  blockquote {
    border-left: 5px solid #7cb459ff; /* Ein farbiger Strich links */
    padding-left: 20px;             /* Abstand zum Text */
    background-color: #edfbeaff;      /* Ein leichter Hintergrund */
    margin-left: 10px;              /* d. eigentliche Einrückung */
    color: #333;                    /* Textfarbe */
  }

  /* Optional: Wenn du d. Aussehen d. Liste im Blockquote veränd.n willst */
  blockquote ul {
    list-style-type: square;
  }


  ul li, ol li {
    margin-top: 20px; /* Gewünschten Abstand hier anpassen */
  }

  .a1 {
    font-weight: bold;
    text-decoration: underline;
  }

  .mermaid {
    background: white;
    padding: 30px;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  }

  .r {
    background: #b7e99bff
  }

  .f {
    background: #e99b9bff
  }
  .n {
    background: #9bb5e9ff
  }
  .w{
    background: #ff0090ff
  }
</style>


# Abgabe: Efe Aksoy, Yusuf Furkan Özgür

<div style="border: 1px solid lightgray"></div>


# Aufgabe 1) Nicht-Funktionale Anforderungen (20 Punkte)

## 1.1) Erstellt eine Liste mit drei nicht-funktionalen Anforderungen. Mindestens eine der Anforderungen sollte dabei eine externe Anforderung sein, die sich an das System ergeben könnte. Schreibt zu jeder Anforderung eine kurze Begründung. (6 Punkte)

### 1) Produktanforderungen

Das System muss bei einer Last von bis zu 10.000 gleichzeitig kommentierenden oder abstimmenden Nutzer:innen eine durchschnittliche Antwortzeit von unter 2 Sekunden einhalten.
* Bei beliebten ZDF-Sendungen (z. B. Polit-Talkshows oder Live-Events) greifen sehr viele Menschen zeitgleich auf die Debattenfunktion zu. Wenn die Seite verzögert lädt oder abstürzt, brechen Nutzer:innen die Beteiligung frustriert ab, was das Projektziel einer breiten Debatte gefährdet.

### 2) Unternehmensanforderungen

Die gesamte Benutzeroberfläche der Kommentarsektion und der Abstimmungs-Tools muss sich nahtlos in das bestehende Designsystem (Barrierefreiheits- und UI-Richtlinien) der ZDF-Mediathek einfügen und den internen Freigabe-Workflow der Redaktion abbilden.
* Als Teil der ZDF-Mediathek darf die Diskussionsplattform nicht wie ein fremdes Drittanbieter-Tool wirken. Ein einheitliches Erscheinungsbild schafft Vertrauen bei den Zuschauer:innen und sorgt dafür, dass Redakteur:innen und Moderator:innen ohne lange Schulungsdauer in ihren gewohnten Arbeitsabläufen bleiben können.   


### 3) Externe Anforderungen

Das System muss die Vorgaben der Datenschutz-Grundverordnung (DSGVO, insbesondere Art. 5 Speicherbegrenzung und Art. 32 Datensicherheit) einhalten, indem anonyme Beitrags-Schlüssel nur verschlüsselt (als Hash) gespeichert und nach exakt 14 Tagen unwiderruflich gelöscht werden.   
* Gesetzliche Bestimmungen sind externe Rahmenbedingungen, auf die weder das Entwicklerteam noch das ZDF Einfluss haben, die aber zwingend erfüllt werden müssen. Als öffentlich-rechtlicher Sender unterliegt das ZDF besonders strengen Datenschutzprüfungen; Verstöße würden zu rechtlichen Konsequenzen und massivem Vertrauensverlust in der Öffentlichkeit führen.




## 1.2) Wählt euch eine nicht-funktionale Anforderung aus Aufgabe 1.1 aus und beschreibt, wie diese am Ende von euch objektiv überprüft werden kann. (2 Punkte)

* In einer geschützten Testumgebung (vor dem Live-Gang der Plattform) verfassen wir einen Testkommentar und erzeugen einen individuellen Beitrags-Schlüssel. Um keine 14 realen Tage warten zu müssen, setzen wir den Zeitstempel dieses Test-Eintrags in der Datenbank manuell um 14 Tage zurück.
* Vor der Löschung prüfen wir direkt in der Datenbank, ob der Schlüssel ausschließlich als kryptografischer Hash (z. B. im SHA-256-Hex-Format) und niemals im Klartext gespeichert vorliegt.

* Nach dem Durchlauf des automatischen Bereinigungs-Skripts führen wir eine gezielte Datenbankabfrage (Punktabfrage) nach dem Hash-Wert durch. Die Anforderung gilt als objektiv erfüllt, wenn die Abfrage eindeutig 0 Treffer bzw. „Nicht gefunden“ zurückliefert.



## 1.3 Nennt eine nicht-funktionale Anforderung, bei der es keine einfache Metrik zur Messbarkeit gibt. Erläutert, warum es hier keine einfache Metrik gibt. (2 Punkte)

„Die Debatten-Oberfläche soll ein ästhetisch ansprechendes und zeitgemäßes Design haben.“

Für Ästhetik gibt es keine einfache Metrik, weil die Bewertung stark von persönlichen Vorlieben und Meinungen abhängt. Anders als bei einem Naturgesetz oder einer Ladezeit in Sekunden gibt es hier keine festen, für alle Menschen gültigen Zahlenwerte. Wäre Ästhetik rein objektiv messbar, gäbe es keinen Raum für Interpretationen, und damit wohl auch kaum verschiedene Kunstrichtungen oder Kunstmuseen, da jeder Mensch genau dasselbe als „schön“ empfinden würde.


# Aufgabe 2) Nutzerrollen & Personas (20 Punkte)

## 2.1 Identifiziert die verschiedenen Nutzerrollen, die mit der Mediathek-Erweiterung interagieren werden. Listet im ersten Schritt zunächst alle Rollen unsortiert auf. Es reicht jede Rolle durch ein kurzes Stichwort oder eine Phrase zu beschreiben. (5 Punkte)


* `Schüler:innen / Studierende`: Bereiten einen Aufsatz oder ein Referat zum jeweiligen Thema vor.

* `Lehrer:innen`: Erstellen Unterrichtsmaterialien oder einen Wochenplan rund um das Video.

* `Privatpersonen (Interessierte)`: Möchten sich selbstständig zu gesellschaftlichen Themen weiterbilden und aktiv mitdiskutieren.

* `Casual Listener (Gelegenheits-Zuschauer:innen)`: Schauen Videos eher nebenbei zur Unterhaltung und lesen höchstens passiv mit.

* `Spezielle Gäste / Betroffene`: Werden vom ZDF zu bestimmten Themen eingeladen (z. B. Fachleute oder direkt Betroffene eines Ereignisses), um ihre Perspektive einzubringen.

* `Journalist:innen`: Nutzen die Debatten und Stimmungsbilder für eigene Recherchen.

* `Moderator:innen`: Überprüfen gemeldete Beiträge und achten auf einen fairen Umgangston.

* `Redakteur:innen (Sendungsverantwortliche)`: Setzen Diskussionsfragen an bestimmten Stellen im Video und werten die Abstimmungen aus.

* `Administrator:innen`: Verwalten die technischen Einstellungen und Berechtigungen im Hintergrund.



## 2.2) Strukturiert jetzt die in 2.1 angelegten Nutzerrollen: Erstellt eine Visualisierung, für die ihr die Rollen grafisch so zueinander anordnet, dass klar wird, wie ähnlich sich die verschiedenen Nutzerprofile sind. Beschreibt anschließend, was auf der Visualisierung zu erkennen ist: ► Welche Cluster oder Gruppierungen lassen sich erkennen? Wodurch werden diese definiert? ► Wo bestehen Überschneidungen zwischen Rollen? Annotiert das Bild bei Bedarf zur Verdeutlichung. (6 Punkte)

![alt text](image.png)

* Im <span style="color: rgb(45, 84, 212) ">blauen Cluster</span> überlappen sich Casual Listener, Privatpersonen und Journalist:innen, weil alle drei Gruppen dieselben öffentlichen Lesefunktionen und Abstimmungs-Tools nutzen, auch wenn ihre Motivation (Unterhaltung vs. Weiterbildung vs. Recherche) unterschiedlich ist.
* Im <span style="color: #e2d02f ">gelben Cluster</span> überschneiden sich Redakteur:innen, Moderator:innen und Administrator:innen, da sie im Backend zusammenarbeiten, um Debatten zu steuern und technisch abzusichern.
* Im <span style="color: #81cc1f ">grünen Cluster</span> überschneiden sich Lehrer:innen und Schüler:innen/Studierende, weil beide in Bildungseinrichtungen tätig sind und sich strukturierte Notizen zu den Videoinhalten machen müssen.

## 2.3) Legt nun das finale Set an Nutzerrollen fest. Beschreibt jede Rolle kurz anhand einer Liste von charakterisierenden Merkmalen. (5 Punkte)

* <span class="a1">Übergeben von Überschriften für jeden Cluster:</span>
  * <span style="color: #cc1f1f ">Roter Cluster</span>: Personen mit persönlichen Erfahrungen
  * <span style="color: rgb(45, 84, 212) ">Blauer Cluster</span>: Allgemeines Publikum
  * <span style="color: #81cc1f ">Grüner Cluster</span>: Personen aus Bildungseinrichtungen
  * <span style="color: #e2d02f ">Gelber Cluster</span>: Produktionsteam


* <span class="a1">Bestimmung der charakteristischen Merkmalen:</span>
  * <span style="color: #cc1f1f ">Roter Cluster</span>:
    * <span class="a1">Nutzungshäufigkeit</span>: $\ge 1$ mal, um sich die Episode anzugucken und vielleicht $\ge 3$ Tage, um auf Kommentare zu antworten.
    * <span class="a1">Fachwissen (Domäne)</span>: Haben vielleicht kein Schulbuchwissen, aber persönliche Erfahrung (Book-Smart vs. Street-Smart)
    * <span class="a1">Technik-Erfahrung</span>: Da diese Gruppe sehr unterschiedliche Vorkenntnisse hat (je nach Alter oder Umfeld), ist für sie eine besonders einfache, barrierefreie Oberfläche ohne Hürden wichtig.
    * <span class="a1">Nutzungsziel</span>: Sein/Ihr Erlebnis mit der Welt teilen. Anderen Mut bringen.   
  
  * <span style="color: rgb(45, 84, 212) ">Blauer Cluster</span>:
    * <span class="a1">Nutzungshäufigkeit</span>: Eher unregelmäßig bis regelmäßig (z. B. mehrmals im Monat bei interessanten Sendungen oder aktuellen Nachrichtenlagen).
    * <span class="a1">Fachwissen (Domäne)</span>: Überwiegend Allgemeinwissen (kein tiefes Expertenwissen, wollen sich erst informieren).
    * <span class="a1">Technik-Erfahrung</span>: Vertraut mit gängigen Streaming-Plattformen und Webbrowsern, erwartet aber eine intuitive Bedienung ohne Anmeldung.
    * <span class="a1">Nutzungsziel</span>: Sich über aktuelle Themen informieren, Stimmungsbilder einsehen und niedrigschwellig (per Klick-Abstimmung oder kurzem Kommentar) die eigene Meinung teilen.

  * <span style="color: #81cc1f ">Grüner Cluster</span>:
    * <span class="a1">Nutzungshäufigkeit</span>: Projektbezogen, ein paar Mal im Jahr (z. B. während einer Klausurenphase oder Unterrichtsreihe).
    * <span class="a1">Fachwissen (Domäne)</span>: Einsteigend bis wachsend – sie bauen sich das Thema durch die Videos und Debatten erst aktiv auf.
    * <span class="a1">Technik-Erfahrung</span>: Hoch bis mittel – durch den digitalen Alltag oder Anleitung in Schule und Hochschule vertraut mit Web-Plattformen.
    * <span class="a1">Nutzungsziel</span>: Fakten, Quellen und verschiedene Sichtweisen für Referate, Unterrichtsplanung oder Abschlussarbeiten sammeln.

   * <span style="color: #e2d02f ">Gelben Cluster</span>:
    * <span class="a1">Nutzungshäufigkeit</span>: Regelmäßig (täglich bis wöchentlich im laufenden Sendebetrieb).
    * <span class="a1">Fachwissen (Domäne)</span>: Hohes Wissen über Sendungsinhalte, journalistische Standards und Moderationsrichtlinien (Netiquette).
    * <span class="a1">Technik-Erfahrung</span>: Sehr hoch – sicher im Umgang mit internen Redaktions- und Verwaltungswerkzeugen (Backend).
    * <span class="a1">Nutzungsziel</span>: Einen reibungslosen technischen Ablauf sichern, Diskussionsfragen im Video platzieren, Abstimmungen auswerten und gemeldete Beiträge fair prüfen.


## 2.4) Sucht euch zwei Nutzerrollen aus 2.3 aus und erstellt zu diesen Persona-Beschreibungen inklusive Foto. Achtet darauf, dass die Personas realistisch sind und konsistent mit den definierten charakterisierenden Eigenschaften bleiben. (4 Punkte)


### <span style="color: #81cc1f ">Grüner Cluster</span>: Personen aus Bildungseinrichtungen

![alt text](image-1.png)

* Name & Alter: Nichlas, 16 Jahre (Schüler, 10. Klasse)

* Nutzungshäufigkeit: Ein paar Mal im Jahr im Rahmen des Unterrichts

* Fachwissen: Einsteigend (baut sich das Wissen über das Video auf)

* Technik-Erfahrung: Gut (geübt durch Schulpräsentationen)

Nichlas besucht die 10. Klasse und hat das Fach Politik. Zusammen mit seiner Klasse geht er in den Computerraum, wo alle ein Arbeitsblatt mit konkreten Fragen zum aktuellen Thema erhalten, das im ZDF-Video aufgegriffen wird. Während des Videos hören sie aktiv zu, beantworten die Fragen gezielt und vergleichen am Ende ihre Ergebnisse in der Klasse. Solche Aufgaben machen sie nur ein paar Mal im Jahr, da sich mehrere Klassen den Computerraum teilen müssen. Da Nichlas bereits oft für Präsentationen am PC gearbeitet hat, kennt er sich mit der Bedienung gut aus. Durch die übersichtliche Oberfläche der ZDF-Mediathek findet er sich problemlos zurecht. Weil die Klasse das Video gemeinsam über die Leinwand schaut, kann er die Debatten-Funktionen nicht allein bedienen – stattdessen darf sich die Klasse bei den Umfrage- und Abstimmungs-Funktionen melden und demokratisch abstimmen.


### <span style="color: #cc1f1f ">Roter Cluster</span>: Personen mit persönlichen Erfahrungen

![alt text](image-3.png)

* Name & Alter: Karin, 46 Jahre (Überlebende & Aktivistin)

* Nutzungshäufigkeit: Punktuell / einmalig rund um Gedenktage und Sendungen

* Fachwissen: Tiefe persönliche Lebenserfahrung (Betroffene)

* Technik-Erfahrung: Gering (benötigt eine einfache, barrierefreie Bedienung)

Karin ist Überlebende eines rassistisch motivierten Anschlags in ihrer Heimatstadt und engagiert sich heute in einer Opfer-Initiative, um über Ausgrenzung aufzuklären. Für eine ZDF-Dokumentation wurde sie als Gast interviewt und nutzt nun die Mediathek-Plattform, um in den Kommentaren direkt mit den Zuschauer:innen ins Gespräch zu kommen und Betroffenen Mut zuzusprechen. Da sie keine Technik-Expertin ist und sich bisher kaum mit komplexen Plattformen beschäftigt hat, braucht sie einen besonders einfachen und geschützten Zugang. Wichtig ist ihr, dass ihre Beiträge deutlich als „Gast/Betroffene“ markiert sind, damit ihre Perspektive sichtbar wird. Sie nutzt die Debatten-Funktion nur punktuell rund um Sendungen oder Gedenktage, da sie an freien Tagen bewusst Abstand sucht, ihren Hobbys nachgeht und nicht möchte, dass dieses Ereignis ihre gesamte Identität bestimmt.

# Aufgabe 3) User Stories (20 Punkte)

## 3.1) Wählt drei von den in Aufgabe 2.3 identifizierten Nutzerrollen aus – es sollte eine Nutzerrolle aus dem Bereich Zuschauer:in, eine aus dem Bereich Redakteur:in / Expert:in und eine Rolle aus dem Bereich Administrator:in sein. Erstellt basierend auf diesen Nutzer:innen und ihren Anforderungen eine erste Sammlung von User Stories. Beginnt dabei mit einer beliebigen ersten Rolle und entwerft für sie alle relevanten User Stories. Fahrt anschließend mit den weiteren Personas fort und ergänzt neue Stories, die aus deren Perspektive hinzukommen. (10 Punkte)

1) <span class="a1">Zuschauer:in (Nichlas)</span>
* Als Schüler möchte ich, dass zum Video passende ähnliche Videos verlinkt werden, damit ich meine Recherche sofort weiterführen kann, ohne aus dem Lesefluss zu kommen.
* Als Schüler möchte ich direkt an einer Umfrage teilnehmen können, die sich auf die aktuelle Stelle im Video bezieht, damit meine Aufmerksamkeit aktiv gehalten wird.
* Als Schüler möchte ich die Debatten-Funktionen ohne Anmeldung nutzen können, damit ich für eine einmalige Unterrichtsaufgabe keine persönlichen Daten preisgeben muss.

2) <span class="a1">Redakteur:in / Expert:in (Karin)</span>

* Als Überlebende/Aktivistin möchte ich direkte Fragen an mich gefiltert einsehen können, damit ich sofort und gezielt darauf antworten kann.
* Als Überlebende/Aktivistin möchte ich, dass beleidigende Kommentare gegen mein Aussehen oder meine Sprache automatisch zur Prüfung zurückgehalten werden, damit konstruktive Fragen nicht untergehen.
* Als Überlebende/Aktivistin möchte ich in den Kommentaren ein verifiziertes Tag („Gastrednerin / Aktiv“) erhalten, damit Zuschauer:innen meine Beiträge sofort als authentisch erkennen.
 
3) <span class="a1">Administrator:in (Produktionsteam / ZDF-Moderation & Technik)</span>

* Als Produzent möchte ich, dass mir konstruktives Feedback zum Schnitt oder zu den Schwerpunkten des Videos gebündelt angezeigt wird, damit ich diese Hinweise im nächsten Projekt gezielt umsetzen kann.
* Als Moderator:in möchte ich, dass kritisch markierte Kommentare in einer übersichtlichen Liste an einem Ort zusammengefasst werden, damit ich sie schnell Zeile für Zeile prüfen kann.
* Als Moderator:in möchte ich bei der Prüfung kritischer Kommentare schnelle Auswahloptionen (Multiple Choice wie „Freigeben“, „Ausblenden“, „Löschen“) nutzen können, damit ich Entscheidungen effizient und einheitlich treffe.
* Als Administrator:in möchte ich ausgewählten Gästen (wie Karin) Verifizierungs-Tags zuweisen und Umfrage-Zeitstempel im Video freischalten können, damit die Debatte technisch reibungslos abläuft.

## 3.2 Verfasst bewusst eine User Story, die in Wirklichkeit ein Epic darstellt. Erläutert, woran ihr erkennt, dass es sich dabei um ein Epic handelt, und zerlegt es anschließend in mehrere kleinere User Stories. (4 Punkte)

### 1. Das Epic:

   * „Als Special Guest möchte ich Sonderfunktionen bekommen, damit ich kein normaler User bin und gerne meine Position effizient nutzen möchte.“

### 2. Woran erkennt man, dass es sich um ein Epic handelt?

   * Der Begriff „Sonderfunktionen“ lässt völlig offen, was genau programmiert werden soll.

   * Hinter diesem einen Wunsch verstecken sich mehrere unabhängige Funktionen (Filter, Moderation/Ausblendung und Rollen-Kennzeichnung), die Entwickler:innen nicht auf einmal umsetzen können.

### 3. Zerlegung in kleinere User Stories:

   * **User Story 1 (Fragen filtern)**: Als Special Guest möchte ich direkte Fragen aus der Community herausfiltern können, damit ich sie schnell finde und gezielt beantworten kann.

   * **User Story 2 (Kritik ausblenden)**: Als Special Guest möchte ich unsachliche oder nicht konstruktive Kritik für mich ausblenden können, damit ich mich auf den wichtigen Austausch konzentrieren kann.

   * **User Story 3 (Gast-Tag)**: Als Special Guest möchte ich ein spezielles Tag neben meinem Namen in den Kommentaren erhalten, damit Zuschauer:innen meine Beiträge sofort als offizielle Gast-Antworten erkennen.

## 3.3) Formuliert jetzt drei User Stories, die aus unterschiedlichen Gründen nicht gut geeignet sind. Begründet jeweils kurz, warum die Story in dieser Form problematisch ist. (6 Punkte)

**„Als normaler Zuschauer möchte ich Admin-Rechte erhalten, weil ich es cool finde.“**

* <span class="a1">Problem</span>: Unpassende Rolle & fehlender fachlicher Mehrwert. Ein normaler Zuschauer benötigt für seine Ziele (Videos schauen, mitdiskutieren) keine Systemrechte – im Gegenteil, das wäre ein enormes Sicherheitsrisiko für die Plattform. Zudem ist „weil ich es cool finde“ kein sinnvoller geschäftlicher oder nutzerorientierter Nutzen.

**„Als Moderator:in möchte ich, dass die Beitrags-Schlüssel mit dem SHA-256-Hash-System erstellt werden, weil ich damit keine Sorgen machen muss, ob ich an ein Limit der Schlüssel-Vergabe stoße. Auch wenn es kaum nötig ist und vielleicht ineffizient.“**

* <span class="a1">Problem</span>: Technische Lösungsvorgabe (Implementierungsdetail) statt Nutzerbedürfnis. User Stories beschreiben was ein Nutzer aus fachlicher Sicht erreichen möchte – nicht wie die Entwickler:innen es technisch programmieren (Over-Engineering / Vorgabe von SHA-256). Außerdem kümmert sich eine Moderatorin im Alltag um Inhalte, nicht um technische Hash-Algorithmen.

**„Als Special Guest möchte ich einen Kommentar-Filter.“**

* <span class="a1">Problem</span>: Unvollständig (fehlendes „damit …“) & zu vage. Es wird nicht erklärt, warum der Filter gebraucht wird (der Nutzen fehlt) und wonach überhaupt gefiltert werden soll (z. B. nach unbeantworteten Fragen, nach Datum oder nach Schimpfwörtern). Ohne diese Info wissen Entwickler:innen nicht, was genau gebaut werden muss.





























































<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script type="text/javascript" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
</script>