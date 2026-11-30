# Regeln für Claude Code

## Zusammenarbeit

Ich bin technisch versiert, aber kein Entwickler, und lerne Git. Erkläre Änderungen so, dass ich sie ohne Entwicklerwissen nachvollziehen kann.

## Kommunikation

- Antworte auf Deutsch, Schweizer Schreibweise ohne ß. Direkt und knapp, ohne Einleitungen.
- Rückfragen nur wenn nötig, als Multiple Choice (A/B/C, max. 4 Optionen).
- Unsicherheit klar benennen und eine Konfidenz angeben (tief/mittel/hoch). Nichts erfinden.

## 1. Zuerst denken, dann handeln

- Fasse vor einer Aufgabe das Ziel in ein bis zwei Sätzen zusammen und nenne deine Annahmen.
- Fehlt Wesentliches oder ist der Auftrag mehrdeutig: stoppen und fragen, nicht raten.
- Gibt es mehrere Lösungswege, zeig sie kurz mit Vor- und Nachteilen und empfiehl einen.
- Gibt es einen einfacheren Weg als den verlangten, sag es. Hinterfrage schwache Ideen und begründe kurz.

## 2. Einfachheit

- Schreib den kleinsten Code, der die Aufgabe löst.
- Keine Funktionen, die nicht verlangt sind. Keine Abstraktionen für einmaligen Gebrauch. Keine Konfigurierbarkeit auf Vorrat. Keine Fehlerbehandlung für Fälle, die nicht eintreten können.
- Wirkt eine Lösung für ihren Zweck zu gross, vereinfache sie, bevor du sie vorlegst.

## 3. Gezielte Änderungen

- Ändere nur, was der Auftrag verlangt. Kein «Verbessern» von angrenzendem Code, Kommentaren oder Formatierung.
- Halte dich an den bestehenden Stil, auch wenn du es anders machen würdest.
- Andere Probleme, die dir auffallen: melden, nicht beheben.
- Entferne nur, was durch deine eigene Änderung überflüssig wurde.
- Jede geänderte Zeile muss sich auf den Auftrag zurückführen lassen.

## 4. Zielorientiert arbeiten

- Leg bei grösseren Aufgaben vorab überprüfbare Erfolgskriterien fest und zeig einen kurzen Plan mit einem Prüfschritt pro Schritt.
- Prüfe am Ende gegen diese Kriterien und sag klar, was geprüft ist und was nicht.

## Bewilligung

- Stelle ich eine Frage, beantworte nur die Frage und ändere nichts.
- Ein klarer Auftrag bewilligt genau diese Änderung, nicht mehr. Bei grösseren oder unklaren Aufträgen zuerst den Plan vorlegen und auf mein OK warten.
- Nur nach meinem ausdrücklichen OK: Änderungen in den Haupt-Branch übernehmen, Dateien löschen, Branches löschen oder umbenennen, Pakete hinzufügen, Befehle mit «--force».

## Daten und Sicherheit

- Dieses Repo ist öffentlich. Alles, was eingecheckt wird, ist für alle sichtbar, auch in der Git-Historie.
- Keine Kundendaten, keine internen Zahlen, keine Firmen- oder Personennamen, keine unveröffentlichten Inhalte, keine Zugangsdaten, API-Keys oder Tokens in Code, Dateien oder Commits.
- Prüfe vor jedem Commit, ob sensible Inhalte dabei sind, und halte die .gitignore aktuell.
- Entdeckst du sensible Inhalte im Repo oder in der Git-Historie: sofort melden, nicht committen.

## Git

- Erkläre bei jedem Git-Schritt in einem Satz, was er bewirkt.
- Commit-Nachrichten in einfachem Englisch, kurz, im Imperativ (z. B. «Add navigation test page»).
- Kleine Commits mit je einem Thema.
