# TodoApp - Meine Aufgabenverwaltung (Version 1.0)

Eine einfache Aufgabenverwaltung als Uebungsprojekt fuer Git.

## Szenario 1: Ein neues Projekt erstellen

### Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?

- **Working Directory (Arbeitsverzeichnis):** Der Ordner mit den Dateien, die man gerade
  sieht und bearbeitet. Änderungen hier sind Git zwar bekannt, aber noch nicht gesichert.
- **Staging Area (Index):** Ein Zwischenbereich. Hier merkt man mit `git add` vor,
  welche Änderungen in den nächsten Commit sollen.
- **Repository (`.git`-Ordner):** Hier speichert Git alle Commits, also die gesamte
  Versionsgeschichte. Mit `git commit` kommen die vorgemerkten Änderungen aus der
  Staging Area dauerhaft ins Repository.

Ablauf: Working Directory → `git add` → Staging Area → `git commit` → Repository

### Warum müssen Dateien vor einem Commit mit `git add` vorgemerkt werden?

So kann man genau steuern, was in einen Commit kommt. Nicht jede Änderung im
Arbeitsverzeichnis gehört automatisch dazu. Man kann z. B. nur bestimmte Dateien oder
Teile davon committen und unfertige oder unpassende Änderungen (Testdateien, temporäre
Dateien) weglassen. Dadurch entstehen kleine, thematisch zusammenhängende Commits.
Außerdem kann man vor dem Commit noch prüfen, was genau gespeichert wird
(`git status`, `git diff --staged`).

### Welche Informationen werden in einem Commit gespeichert?

- ein **Snapshot** des Projektstands (alle vorgemerkten Dateien zu diesem Zeitpunkt)
- **Autor:in** (Name und E-Mail) und **Committer**
- **Zeitstempel** (Datum und Uhrzeit)
- die **Commit-Nachricht**
- ein Verweis auf den/die **Eltern-Commit(s)**, wodurch die Versionsgeschichte entsteht
- eine eindeutige **Commit-ID (SHA-Hash)**, die aus diesen Inhalten berechnet wird

## Szenario 2: Änderungen nachvollziehen

### Was zeigt `git diff` an?

`git diff` zeigt die Unterschiede zwischen dem **Working Directory** und der
**Staging Area**. Man sieht also alle Änderungen, die man an Dateien gemacht, aber noch
nicht mit `git add` vorgemerkt hat. Hinzugefügte Zeilen sind mit `+` markiert,
gelöschte mit `-`. Die Zeile `@@ -1,3 +1,5 @@` gibt an, welcher Zeilenbereich betroffen
ist: vorher 3 Zeilen ab Zeile 1, nachher 5 Zeilen ab Zeile 1.

### Worin unterscheiden sich `git diff` und `git diff --staged`?

- **`git diff`** vergleicht das Working Directory mit der Staging Area. Es zeigt also
  Änderungen, die **noch nicht vorgemerkt** sind.
- **`git diff --staged`** (gleichbedeutend mit `--cached`) vergleicht die Staging Area
  mit dem letzten Commit. Es zeigt Änderungen, die **vorgemerkt, aber noch nicht
  committet** sind, also genau das, was der nächste Commit enthalten würde.

In der Übung hat `git diff` vor `git add todo.txt` die zwei neuen Aufgaben angezeigt,
danach nichts mehr. Ab diesem Zeitpunkt hat sie nur noch `git diff --staged` gezeigt.

### Warum sind aussagekräftige Commit-Nachrichten wichtig?

- Man kann die **Historie nachvollziehen**: Mit `git log` sieht man schnell, was wann
  und warum geändert wurde, ohne jeden Commit im Detail ansehen zu müssen.
- Sie helfen bei der **Zusammenarbeit**, weil Teammitglieder Änderungen verstehen,
  ohne nachfragen zu müssen.
- Man **findet Fehler leichter**: Wenn ein Problem auftaucht, sieht man, welcher Commit
  dafür verantwortlich sein könnte, und kann ihn gezielt rückgängig machen
  (z. B. mit `git revert`).
- Es ist **Dokumentation**: Die Nachrichten erklären das „Warum“ hinter einer Änderung,
  das man aus dem Code allein oft nicht erkennt.

Beispiel: `"Zwei neue Aufgaben zu todo.txt hinzugefügt"` statt `"update"` oder `"fix"`.

## Szenario 3: Einen Fehler rückgängig machen

### Was ist der Unterschied zwischen `git restore` und `git restore --staged`?

- **`git restore <datei>`** setzt die Datei im **Working Directory** auf den Stand der
  Staging Area zurück. Wenn nichts vorgemerkt ist, entspricht das dem Stand des letzten
  Commits. Die nicht vorgemerkten Änderungen an der Datei werden **verworfen**.
  In der Übung wurden so die gelöschten Zeilen in `todo.txt` wiederhergestellt.
- **`git restore --staged <datei>`** nimmt die Datei nur **aus der Staging Area**
  heraus (unstage). Die Staging Area wird wieder auf den Stand des letzten Commits
  gesetzt. Die Änderungen im Working Directory **bleiben erhalten**. Sie sind danach
  nur nicht mehr für den nächsten Commit vorgemerkt.
  Das ist also das Gegenstück zu `git add`.

Kurz gesagt: `git restore` wirkt auf das Working Directory, `git restore --staged`
wirkt auf die Staging Area.

### Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?

Bei `git restore <datei>` gehen **alle Änderungen im Working Directory verloren, die
noch nicht vorgemerkt (gestaged) oder committet wurden**. Sie werden ohne Nachfrage
überschrieben und lassen sich mit Git nicht wiederherstellen, weil Git sie nie
gespeichert hat.

Nicht betroffen sind:
- Änderungen, die bereits in der **Staging Area** liegen (die Datei wird auf genau diesen
  Stand zurückgesetzt),
- alle **committeten** Stände, die im Repository bleiben,
- andere Dateien, die nicht angegeben wurden.

Bei `git restore --staged` geht **nichts** verloren, weil nur die Vormerkung aufgehoben
wird.

## Szenario 4: Ein neues Feature entwickeln (Branching)

### Warum verwendet man Branches?

Ein Branch ist ein eigener Entwicklungszweig, technisch gesehen ein beweglicher Zeiger
auf einen Commit. Mit Branches kann man **parallel und voneinander getrennt** an
verschiedenen Dingen arbeiten (neue Features, Bugfixes, Experimente), ohne den
Hauptstand (`main`) zu verändern. Erst wenn die Arbeit fertig und getestet ist, wird
sie zusammengeführt (Merge). In der Übung wurden die Prioritäten im Branch
`feature-priorities` entwickelt, während `main` unverändert blieb.

### Was passiert mit den Dateien beim Wechsel zwischen Branches?

Bei `git switch <branch>` passt Git das **Working Directory** an den Stand des letzten
Commits auf dem Ziel-Branch an:
- Dateien werden auf den Stand des anderen Branches geändert,
- Dateien, die es nur im anderen Branch gibt, werden angelegt,
- Dateien, die es dort nicht gibt, werden entfernt.

In der Übung enthielt `todo.txt` auf `feature-priorities` die Prioritäten. Nach
`git switch main` waren sie im Arbeitsverzeichnis wieder weg. Sie sind aber nicht
gelöscht, sondern weiter im Feature-Branch gespeichert.

Noch nicht committete Änderungen werden mitgenommen, solange sie nicht mit dem
Ziel-Branch kollidieren. Sonst verweigert Git den Wechsel. Dann muss man vorher
committen oder die Änderungen mit `git stash` zwischenspeichern.

### Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?

- **Stabiler Hauptbranch:** `main` bleibt lauffähig, auch wenn das Feature noch
  unfertig oder fehlerhaft ist.
- **Isolation:** Änderungen verschiedener Features beeinflussen sich nicht gegenseitig.
- **Paralleles Arbeiten im Team:** Mehrere Personen können gleichzeitig an
  unterschiedlichen Features arbeiten.
- **Einfaches Verwerfen:** Wenn sich eine Idee nicht bewährt, löscht man einfach den
  Branch, ohne dass `main` betroffen ist.
- **Übersichtliche Historie und Review:** Die Commits eines Features sind
  zusammengefasst und lassen sich vor dem Merge gezielt prüfen (z. B. per Pull Request).

## Szenario 5: Das neue Feature integrieren (Merge)

### Was passiert bei einem Merge?

Bei `git merge <branch>` werden die Änderungen eines anderen Branches in den aktuellen
Branch übernommen (hier: `feature-priorities` in `main`). Git sucht dazu den
**gemeinsamen Vorfahren** (Merge-Base) beider Branches und vergleicht, was seitdem auf
beiden Seiten geändert wurde:
- Wurde nur auf einer Seite etwas geändert, übernimmt Git das automatisch.
- Wurden auf beiden Seiten **verschiedene** Stellen geändert, kombiniert Git die
  Änderungen und erstellt einen **Merge-Commit** mit zwei Eltern-Commits
  (Three-Way-Merge).
- Wurde auf beiden Seiten **dieselbe** Stelle unterschiedlich geändert, entsteht ein
  **Merge-Konflikt**, den man manuell lösen muss (siehe Szenario 6).

Der Branch, der hineingemergt wird, bleibt dabei unverändert.

### Was versteht man unter einem Fast-Forward-Merge?

Ein Fast-Forward-Merge ist möglich, wenn der Zielbranch (`main`) seit dem Abzweigen des
Feature-Branches **keine eigenen neuen Commits** bekommen hat. Die Historie ist dann
linear, und Git muss nichts zusammenführen. Es schiebt einfach den Zeiger von `main`
nach vorne auf den letzten Commit des Feature-Branches. Dabei entsteht **kein
Merge-Commit**.

    vorher:  A ── B          (main)
                   └── C ── D  (feature-priorities)
    nachher: A ── B ── C ── D  (main, feature-priorities)

Bei `git pull` zeigt Git das mit der Meldung `Fast-forward` an. Wenn beide Branches
eigene Commits haben, ist kein Fast-Forward möglich, und es entsteht ein Merge-Commit.

### Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?

Ein Branch ist nur ein **Zeiger auf einen Commit**, keine Kopie der Dateien. Nach dem
Merge sind alle Commits des Feature-Branches in der Historie von `main` enthalten.
Wenn man den Branch löscht, entfernt man nur den Namen bzw. Zeiger. **Die Commits und
Änderungen gehen nicht verloren.** Das Löschen hält das Repository übersichtlich, weil
nur aktive Branches übrig bleiben.

`git branch -d` löscht einen Branch nur, wenn er bereits vollständig gemergt wurde.
Ungemergte Arbeit kann man damit also nicht versehentlich verlieren. Dafür bräuchte
man `-D`.

## Szenario 6: Einen Merge-Konflikt lösen

### Wann entsteht ein Merge-Konflikt?

Ein Merge-Konflikt entsteht, wenn zwei Branches seit ihrem gemeinsamen Vorfahren
**dieselbe Stelle in derselben Datei unterschiedlich geändert** haben. Git kann dann
nicht automatisch entscheiden, welche Version richtig ist. Typische Fälle:
- dieselbe Zeile wurde auf beiden Branches verschieden geändert (in der Übung: die
  Überschrift in `README.md` auf `main` und auf `feature-layout`),
- eine Datei wurde auf einem Branch geändert und auf dem anderen gelöscht.

Änderungen an **verschiedenen** Stellen oder in verschiedenen Dateien führt Git dagegen
automatisch zusammen.

### Wie kennzeichnet Git widersprüchliche Änderungen?

Git bricht den Merge ab und meldet `CONFLICT (content): Merge conflict in README.md`.
Mit `git status` erscheint die Datei unter **„Unmerged paths“** als `both modified`.
In der Datei selbst markiert Git die betroffene Stelle mit **Konfliktmarkern**:

    <<<<<<< HEAD
    # TodoApp – Aufgabenverwaltung
    =======
    # TodoApp – Meine To-do-Liste
    >>>>>>> feature-layout

- zwischen `<<<<<<< HEAD` und `=======`: die Version des aktuellen Branches (`main`)
- zwischen `=======` und `>>>>>>> feature-layout`: die Version des Branches, der
  hineingemergt wird

Mit `git diff` sieht man die widersprüchlichen Stellen ebenfalls.

### Wie kann ein Merge-Konflikt aufgelöst werden?

1. Mit `git status` herausfinden, welche Dateien betroffen sind.
2. Die Datei öffnen und an jeder markierten Stelle entscheiden: eine Version behalten,
   die andere behalten oder beide sinnvoll kombinieren.
3. **Alle Konfliktmarker** (`<<<<<<<`, `=======`, `>>>>>>>`) entfernen.
4. Die gelöste Datei mit `git add <datei>` als „gelöst“ markieren.
5. Den Merge mit `git commit` abschließen. Dabei entsteht ein Merge-Commit.

Alternativ kann man den Merge mit `git merge --abort` abbrechen und zum Stand vor dem
Merge zurückkehren. Viele Editoren (z. B. VS Code, IntelliJ) bieten außerdem
Schaltflächen wie „Accept Current / Incoming / Both“, um Konflikte zu lösen.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

### Wie funktioniert `git revert`?

`git revert <commit-id>` macht die Änderungen eines bestimmten Commits rückgängig.
Git berechnet dazu die **Gegenänderung** (Inverse) des angegebenen Commits: Zeilen,
die dort hinzugefügt wurden, werden entfernt, und entfernte Zeilen werden wieder
eingefügt. Diese Gegenänderung wird als **neuer Commit** gespeichert. Standardmäßig
öffnet sich ein Editor für die Nachricht, z. B. `Revert "Szenario 7: Fehler eingefügt"`.

In der Übung: Ein Fehler in `todo.txt` wurde committet. Mit `git log` wurde die
Commit-ID gesucht, mit `git show <id>` der Commit angesehen, und mit
`git revert <id>` wurde er rückgängig gemacht. `todo.txt` ist danach wieder korrekt.

### Warum wird beim Revert ein neuer Commit erzeugt?

- Die **bestehende Versionsgeschichte bleibt unverändert**. Kein Commit wird gelöscht
  oder umgeschrieben. Man sieht nachvollziehbar, dass ein Fehler gemacht und wieder
  korrigiert wurde.
- Das ist **sicher für die Teamarbeit**: Wurde der fehlerhafte Commit schon gepusht,
  haben andere ihn vielleicht schon. Würde man die Historie nachträglich ändern,
  würden die Stände auseinanderlaufen. Ein neuer Commit kann dagegen ganz normal
  gepusht und von allen gepullt werden.
- Der Revert selbst ist wieder ein normaler Commit und kann bei Bedarf ebenfalls
  rückgängig gemacht werden.

### Was ist der Unterschied zwischen `git revert` und `git reset`?

| | `git revert` | `git reset` |
|---|---|---|
| Vorgehen | erstellt einen **neuen Commit**, der die Änderungen aufhebt | setzt den Branch-Zeiger auf einen **früheren Commit zurück** |
| Historie | bleibt erhalten, wird nur ergänzt | wird umgeschrieben, spätere Commits

## Szenario 8: Änderungen vorübergehend sichern (Stashing)

### Wozu dient `git stash`?

`git stash` speichert alle **noch nicht committeten Änderungen** (im Working Directory
und in der Staging Area) vorübergehend in einem eigenen Zwischenspeicher, dem
Stash-Stack. Danach ist das Arbeitsverzeichnis wieder **sauber**, also auf dem Stand des
letzten Commits. So kann man den Branch wechseln oder anderes erledigen, ohne einen
unfertigen Commit erstellen zu müssen. Später holt man die Änderungen wieder zurück.

- `git stash list` zeigt alle gespeicherten Stashes (`stash@{0}`, `stash@{1}`, …).
- Standardmäßig werden nur Dateien gesichert, die Git bereits verfolgt. Neue,
  ungetrackte Dateien sichert man mit `git stash -u`.

In der Übung: Nach der Änderung an `todo.txt` und `git stash` zeigte `git status`
„nothing to commit, working tree clean“. Nach dem Branch-Wechsel hin und zurück
wurden die Änderungen mit `git stash pop` wiederhergestellt.

### Wann ist Stashing sinnvoll?

- Man muss **dringend auf einen anderen Branch wechseln** (z. B. für einen Bugfix auf
  `main`), aber die aktuelle Arbeit ist noch nicht fertig für einen Commit.
- Git **verweigert den Branch-Wechsel oder `git pull`**, weil lokale Änderungen mit dem
  Ziel kollidieren würden.
- Man hat versehentlich **auf dem falschen Branch** gearbeitet. Man stasht, wechselt
  den Branch und holt die Änderungen dort wieder zurück.
- Man will kurz den **sauberen Stand testen** und danach mit den eigenen Änderungen
  weitermachen.

Für längere Unterbrechungen ist ein (Zwischen-)Commit auf einem eigenen Branch
besser, weil Stashes leicht vergessen werden und nicht gepusht werden.

### Was ist der Unterschied zwischen `git stash apply` und `git stash pop`?

Beide holen die gesicherten Änderungen zurück ins Working Directory:
- **`git stash apply`** wendet den Stash an, **behält ihn aber im Stash-Stack**. Man
  kann ihn also erneut verwenden, z. B. auf einem anderen Branch.
- **`git stash pop`** wendet den Stash an und **löscht ihn danach aus dem Stack**
  (entspricht `apply` + `drop`).

Wenn beim Zurückholen ein Konflikt auftritt, wird der Stash auch bei `pop` **nicht**
gelöscht, damit nichts verloren geht. Er muss dann nach dem Lösen manuell mit
`git stash drop` entfernt werden.

## Szenario 9: Mit einem Remote-Repository arbeiten

### Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?

- Das **lokale Repository** liegt auf dem eigenen Rechner (im `.git`-Ordner des
  Projekts). Hier arbeitet, committet, branched und merged man, auch ganz ohne
  Internetverbindung. Es enthält die vollständige Versionsgeschichte.
- Das **Remote-Repository** liegt auf einem Server (hier GitHub:
  `https://github.com/leoniehafner/TodoApp`). Es dient als **gemeinsamer zentraler
  Stand**, über den man Änderungen mit anderen austauscht. Außerdem ist es ein Backup.

Die beiden synchronisieren sich **nicht automatisch**. Man muss Änderungen bewusst
hochladen (`git push`)


## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

### Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?

- Es gibt ein **gemeinsames Remote-Repository** (z. B. auf GitHub), und jede Person
  hat mit `git clone` eine **eigene vollständige lokale Kopie** davon.
- Jede Person entwickelt ihre Funktion auf einem **eigenen Feature-Branch**
  (z. B. `feature-a`, `feature-b`). So beeinflussen sich die Änderungen während der
  Entwicklung nicht gegenseitig.
- Man **committet lokal** und überträgt die Branches mit `git push` auf das Remote.
- Fertige Features werden über **Pull Requests** geprüft und in `main` integriert.
- Mit `git fetch` / `git pull` holt man regelmäßig den aktuellen Stand der anderen.
  Eventuelle Merge-Konflikte löst man dabei lokal (siehe Szenario 6).

Git ist **verteilt**. Jede Person kann unabhängig und auch offline arbeiten, und
zusammengeführt wird erst beim Mergen.

### Welche Aufgabe haben Pull Requests bzw. Merge Requests?

Ein Pull Request (GitHub) bzw. Merge Request (GitLab) ist eine **Anfrage, einen Branch in
einen anderen (meist `main`) zu integrieren**. Er dient dazu:
- **Code-Review:** Andere Teammitglieder sehen sich die Änderungen (Diff) an,
  kommentieren sie und können Verbesserungen verlangen, bevor gemergt wird.
- **Qualitätssicherung:** Oft laufen automatische Tests oder Prüfungen (CI), bevor ein
  Merge erlaubt ist.
- **Diskussion und Dokumentation:** Beschreibung, Kommentare und Entscheidungen zu
  einer Änderung sind an einer Stelle nachvollziehbar gespeichert.
- **Kontrollierte Integration:** Konflikte werden angezeigt, und erst nach Freigabe wird
  über die Weboberfläche gemergt.

### Warum sollte der Hauptbranch möglichst stabil bleiben?

- `main` ist die **gemeinsame Basis**: Alle erstellen neue Branches davon und holen sich
  von dort den aktuellen Stand. Ist `main` fehlerhaft, sind alle betroffen.
- `main` entspricht meist der **auslieferbaren bzw. produktiven Version**. Sie muss
  jederzeit funktionieren und bereit für ein Release sein.
- Fehler lassen sich leichter finden, wenn in `main` nur **geprüfter, getesteter Code**
  landet.
- Unfertige oder experimentelle Arbeit gehört deshalb in Feature-Branches und kommt
  erst nach Review per Pull Request in `main`.
