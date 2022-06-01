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