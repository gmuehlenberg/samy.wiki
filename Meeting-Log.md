### 3. Treffen mit Georg, 27.04.2022

27.04.2022
Drittes Weekly dev meeting
Clemens Möllenhoff, Ann-Marie Krey, Narek Martirosyan, Georg

#### Georg Content 
1. Troubleshooting
2. Vorstellung MVU+Bloc Testprojekt
Georg macht PR mit Basisprojekt auf feature branch
die anderen schauen sich das an
3. App-Architektur bzw Use Cases 

#### Git-Intro
- create upstream- https://github.com/nvbn/thefuck
- git checkout -b neuerbranchname // *erzeugt einen neuen branch*
- git push --set-upstream origin feature/neuerbranchname // *erzeugt einen Upstream*
- git log *-> zeigt alle bisherigen Commits auf dem aktuellen Branch*
- git merge --squash *-> mergt und zerschlägt die Change-Infos aus allen vorherigen Commits des germergten Branches*
- git fetch *-> muss man von Zeit zu Zeit mal machen, damit liest Git die Struktur des Repos auf dem entfernten Git-Server ein*
- git checkout *-> verändert technisch gesehen, wohin der HEAD zeigt (das ist der Pointer, der auf den eigenen letzten Commit zeigt*

#### Flutter
- pubspec.yaml
 - beinhaltet Dependencies des Flutter Projekts
- flutter analyze
 - Durchsucht den Code auf Fehler
- flutter format .
 - ein guter Zeitpunkt, das auszuführen ist vor jedem Pull Request
- MultiBlocProvider Widget in build()

 
### 8. Treffen mit Georg, 01.06.2022
Anni und Clemens sind da, Narek ist unterwegs.
- Georg hat angefangen ein SAMY Backend zu implementieren
- IETF haut Standards raus für Programmieren, API 
- Monaden: Funktion, die um ein Objekt rumgelegt wird (vorhanden oder nicht vorhanden) in Dart: Option
- bei Eingabe beim SignUp ist nicht klar, müssen nicht unbedingt Daten eingegeben werden, daher legen wir um den User ein Option (wie in Java optional)
  - wenn Variable leer bleibt Option drumlegen
- Zugriff auf Daten über getOrElse
- bis zum nächsten Mal: Error fixen, Georg: erstellt einen Zeitplan für die nächsten 2-3 Wochen, Backend

### 9. Treffen mit Georg 08.06.2022

#### Narek und Clemens haben vormittags gebastelt und zeigen die Ergebnisse
- Gibt jetzt nen Offers-BLOC
- Die offers_view zeigt dem Nutzer alle Angebote an, die andere Nutzer eingestellt haben
 - Spezialitäten dabei
    - offerComponent()
    - ListView.Builder

#### Georg hat SAMY Backend gebaut und zeigt es uns (NodeJS):
  - Georg hat das auf Google Cloud deployed
    - Anmeldung mit Google Konto
  - Google Cloud Run: Serverless Ausführungsumgebung für Node.JS und weitere Systeme  
  - Create Service: Repository verlinken via GitHub oder Projektordner (NodeJS) direkt hochladen; Instanzen festlegen (0, wenn Maschine nicht dauerhaft laufen soll (führt dann aber zu einem mehrsekündigen Cold-Start bei der ersten Anfrage seit langer Zeit), 1-3 ist ein guter Standardwert)
  - ReadMe lesen!
  - JS-Code: 
    - Express-Anwendung
    - ICE In-Memory-DB
    - UUID wird beim Inserten neuer User von JS-Code automatisch generiert
    - JS-Code validiert Eingaben bevor sie in die DB geschrieben werden
      - Smart ist, an dieser Stelle ein Validierungs-Framework zu verwenden (müssen wir nicht machen, aber allgemein gut zu wissen). Die Validierung ("Validation & Sanitization") umfasst semantisch Überprüfung (z.B. Nachname > 3 Buchstaben, aber weniger als 20, etc.) und sicherheitsrelevante (um z.B. SQL-Injections zu verhindern)
      - Thema SQL-Injection vermeiden: Best Practice ist es, die Querys, die die NodeJS-Anwendung auf der DB ausführt, erstmal mit Platzhalter zu versehen und den Input, der aus dem Web kommt(=das, was auf der DB abgefragt werden soll, wie Usernames etc.) erstmal durch eine SQL-Library laufen zu lassen, die das dann überprüft und danach die überprüften Inputs in die Platzhalter setzt und die Query ausführt.
    - SAMY App muss die ID speichern
    - Code liegt in Georg's GitHub-Repo
  - Usage
    - Curlen (GET/POST) der API an den passenden Endpoint mit Token im Header (-H)
    - ohne Token kommt immer 401 unauthorized
 
#### ToDos  
  - Backend an Flutter-App "anbauen" --> HTTP Client bauen
    - Das hier benutzen: https://pub.dev/packages/rest_client
  - Georg: Zeitplan ausarbeiten für die nächsten drei Wochen
  - Überlegen, welche weiteren Endpunkte benötigt werden (Adden, Deleten, Suchen von Offers, welche weiteren?)
  - Weiter an der App basteln