---
title: "Architecture Spine: statistik-qlik"
template: arch-spine
label: "Architecture Spine"
version: 1.0.0
category: delivery
status: final
created: 2026-12-06
updated: 2026-12-06
sources:
  - ../initiative-statistik-qlik.md
---

# Architecture Spine: statistik-qlik

## Table of Contents

- [Context and inherited invariants](#context-and-inherited-invariants)
- [Design paradigm and boundaries](#design-paradigm-and-boundaries)
- [Invariants and decisions](#invariants-and-decisions): AD-1 bis AD-6
- [Consistency conventions](#consistency-conventions)
- [Stack](#stack)
- [Structural seed and operations](#structural-seed-and-operations)
- [Contract index](#contract-index)
- [Explicitly deferred decisions](#explicitly-deferred-decisions)
- [Open questions](#open-questions): OD-1 bis OD-3

## Context and inherited invariants

Initiative: [statistik-qlik](../initiative-statistik-qlik.md). Es gibt noch kein PRD und keine numerischen Ziele (`OKR-N`) oder Invarianten (`INV-N`). Kein übergeordnetes `arch-enterprise`. Brownfield-Konventionen gibt es nicht, beide Repos enthalten nur eine README und `AGENTS.md`.

Zwei Repos (Git-Submodule des Workspace `bmad-polyrepo`):

| Repo | Rolle | Gesetzt |
|---|---|---|
| `statistik` | Nimmt Statistik-Events von RabbitMQ entgegen, schreibt nach PostgreSQL. Besitzt das Datenbankschema. | Spring Boot 4, Java 21, Maven |
| `qlik` | Qlik-Sense-App, zeigt die Daten aus `statistik`. Liest direkt aus der PostgreSQL-Datenbank, nur lesend. | Qlik Sense Client-Managed (on premise) |

## Design paradigm and boundaries

`statistik` ist **ein einziger Dienst** (eine Spring-Boot-Anwendung), kein getrenntes Backend und keine Mikroservices. Er hat eine Aufgabe: Events annehmen, prüfen und in PostgreSQL schreiben. Der Aufbau folgt der **Onion-Architektur** auf Basis von **Domain-Driven Design** und nutzt **jMolecules** (AD-5). `qlik` ist ein reiner Leser der Datenbank.

Paketstruktur von `statistik`:

| Paket | Inhalt |
|---|---|
| `statistik.domain` | Der eigentliche Code der Eventverarbeitung, ohne Abhängigkeit zu RabbitMQ |
| `statistik.application` | Pro Use Case ein Application Service, der die Domäne aufruft |
| `statistik.infrastructure.event` | Der RabbitMQ-Client |
| `statistik.infrastructure.persistence` | Die Spring-Data-JDBC-Umsetzung der Repository-Schnittstelle aus `statistik.domain` (AD-6) |

Die Abhängigkeit zeigt immer nach innen: `infrastructure` kennt `application`, `application` kennt `domain`, und `domain` kennt weder `application` noch `infrastructure`.

```mermaid
flowchart LR
    EV["statistik.infrastructure.event (RabbitMQ-Client)"] -->|ruft auf| AP["statistik.application (ein Application Service pro Use Case)"]
    AP -->|ruft auf| DO["statistik.domain (Eventverarbeitung)"]
```

| Baustein | Besitzt | Darf nicht |
|---|---|---|
| `statistik` | Schreibzugriff auf die Datenbank, das Schema (AD-2), den Event-Eingang und die Dead-Letter-Queue (AD-3) | Qlik-Logik kennen |
| `qlik` | Lesezugriff über einen Nur-Lese-Benutzer (AD-1), Ladeskripte und App | In die Datenbank schreiben |

Es gibt weder Authentifizierung für Endnutzer noch Mandanten, noch Audit-Anforderungen im Dienst. Das ist nicht genannt, also bleibt es draußen. Telemetrie, die numerische Ziele belegt, ist offen, weil es noch keine Ziele gibt (OD-2).

```mermaid
flowchart LR
    RMQ[RabbitMQ] -->|Statistik-Events| ST[statistik]
    ST -->|schreibt| DB[(PostgreSQL)]
    ST -->|nicht verarbeitbar| DLQ[Dead-Letter-Queue]
    DB -->|liest, nur lesend| QL[qlik]
```

Die Pfeile zeigen den Datenfluss. `qlik` hängt nur an der Datenbank und nie am Dienst `statistik`.

## Invariants and decisions

### AD-1 — Qlik liest direkt aus den Tabellen [ADOPTED]
- **Binds:** all
- **Prevents:** Eine Sichtschicht (Views) ohne Nutzen und eine zweite Schnittstelle neben der Datenbank.
- **Rule:** Die Datenbank dient nur `qlik`. `qlik` liest direkt aus den Tabellen von `statistik`, über einen eigenen Nur-Lese-Benutzer. Das Umbenennen oder Löschen von Tabellen und Spalten und das Ändern von Typen gilt als Vertragsänderung und wird vorab im Repo `qlik` geprüft.
- **Why:** Die Datenbank hat nur einen Leser, Sichten wären Pflegeaufwand ohne Gegenwert. Neu bewerten, sobald ein zweiter Leser hinzukommt.

### AD-2 — Schema nur mit Liquibase (YAML) [ADOPTED]
- **Binds:** all
- **Prevents:** Schemaänderungen von Hand auf der Datenbank und Changelogs in gemischten Formaten.
- **Rule:** `statistik` verwaltet das Datenbankschema ausschließlich mit Liquibase-Changelogs im YAML-Format. Kein manuelles DDL auf der Datenbank.
- **Why:** Versionierte, nachvollziehbare Änderungen, vom Team gewählt.

### AD-3 — Fehlgeschlagene Events landen in einer Dead-Letter-Queue [ADOPTED]
- **Binds:** `statistik`
- **Prevents:** Stillschweigend verworfene Events und eine blockierte Queue durch eine Nachricht, die sich nie verarbeiten lässt.
- **Rule:** `statistik` leitet jedes Event, das nicht verarbeitet werden kann, in eine Dead-Letter-Queue um. Der Dienst verwirft kein Event und wiederholt es nicht endlos.
- **Why:** Kein Datenverlust, und die Verarbeitung der übrigen Events läuft weiter. Anzahl der Wiederholungen und Wartezeit sind aufgeschoben.

### AD-4 — Spring Data JDBC statt JPA [ADOPTED]
- **Binds:** `statistik`
- **Prevents:** Gemischter Datenzugriff mit JPA und JDBC im selben Dienst und ein Schema, das ein Framework statt Liquibase erzeugt.
- **Rule:** `statistik` greift mit Spring Data JDBC auf die Datenbank zu. JPA und Hibernate kommen nicht zum Einsatz. Das Schema entsteht nur durch Liquibase (AD-2).
- **Why:** Vom Team gewählt. Ein Entity entspricht direkt einer Tabelle, daher stimmen Klassen- und Tabellenname überein.

### AD-5 — Onion-Architektur mit DDD und jMolecules [ADOPTED]
- **Binds:** `statistik`
- **Prevents:** RabbitMQ-Klassen in der Fachlogik und eine Verarbeitung, die sich nur über den Broker testen lässt.
- **Rule:** `statistik` folgt der Onion-Architektur auf Basis von Domain-Driven Design. `statistik.domain` enthält den Code der Eventverarbeitung. `statistik.domain` importiert nichts aus `statistik.application`, nichts aus `statistik.infrastructure` und nichts aus RabbitMQ. `statistik.application` enthält pro Use Case genau einen Application Service, der die Domäne aufruft. `statistik.infrastructure.event` enthält den RabbitMQ-Client. Der Client ruft nur Application Services auf, nie die Domäne direkt. Die Pakete sind mit den Ringen der jMolecules-Onion-Architektur in der Variante simplified gekennzeichnet: Domain, Application und Infrastructure. Ein ArchUnit-Test mit `jmolecules-archunit` prüft diese Ringe.
- **Why:** Vom Team gewählt. Die Eventverarbeitung bleibt unabhängig vom Broker und ohne ihn testbar. Ein Test schlägt beim ersten Verstoß fehl, eine Regel in Prosa nicht.

### AD-6 — Repository-Schnittstelle in der Domäne, Umsetzung in der Infrastruktur [ADOPTED]
- **Binds:** `statistik`
- **Prevents:** Spring-Data-JDBC-Klassen in der Domäne und ein Datenbankzugriff am Application Service vorbei.
- **Rule:** Die Repository-Schnittstelle liegt in `statistik.domain`. Die Spring-Data-JDBC-Umsetzung liegt in `statistik.infrastructure.persistence`. Domäne und Application Services kennen nur die Schnittstelle.
- **Why:** Gehört zur Onion-Architektur (AD-5): die Domäne bleibt frei von Datenbankdetails.

## Consistency conventions

| Concern | Convention |
|---|---|
| Namen von Tabellen | Der Tabellenname ist deutsch und entspricht dem Namen der Entity-Klasse, klein geschrieben. Ein zusammengesetztes deutsches Nomen bleibt ein Wort, ohne Binnenversalien und ohne Unterstrich (zum Beispiel `Statistikereignis` und `statistikereignis`). Kein `@Table`, das einen abweichenden Namen setzt. |
| Schreibweise der Namen | Tabellen sind klein geschrieben und ohne Anführungszeichen ansprechbar. Die Namensstrategie von Spring Data JDBC wird so eingestellt, dass sie genau diese Namen erzeugt. Grund: Spring Data JDBC setzt Namen sonst in Anführungszeichen, und die Dokumentation zeigt Großbuchstaben als Beispiel. `qlik` müsste die Tabellen sonst groß und in Anführungszeichen schreiben. |
| Namen von Spalten | Spalten sind deutsch und folgen den Attributnamen der Entity nach derselben Regel wie Tabellen. [ASSUMPTION: Die Vorgabe nannte nur Tabellen.] |
| Zeitstempel | Spalten vom Typ `timestamptz`. |
| Liquibase | Ein Haupt-Changelog `db/changelog/db.changelog-master.yaml` (unter `src/main/resources`), das Spring Boot beim Start findet und ausführt. Es bindet einzelne YAML-Dateien ein. |

## Stack

Geprüft am 2026-12-06 per Websuche. Patch-Versionen stehen nicht fest, weil die Suchergebnisse sich widersprachen. Sie kommen aus der `pom.xml`, sobald es sie gibt.

| Name | Version |
|---|---|
| Java | 21 (gesetzt; Spring Boot 4 verlangt mindestens 17 und unterstützt bis 25) |
| Spring Boot | 4.x, Linie 4.0 oder neuer [ASSUMPTION: genaue Version beim Anlegen der `pom.xml` festlegen] |
| Maven | 3.6.3 oder neuer (Mindestversion laut Spring-Boot-4.0-Dokumentation) |
| Liquibase | YAML-Changelogs (AD-2); Version über die Abhängigkeitsverwaltung von Spring Boot, nicht separat festschreiben [ASSUMPTION] |
| Spring Data JDBC | Version über die Abhängigkeitsverwaltung von Spring Boot (AD-4) |
| jMolecules | Module `jmolecules-onion-architecture` (Variante simplified), DDD und `jmolecules-archunit` (AD-5). Auf Maven Central sah ich 1.10.0, eine andere Quelle nennt 1.9.0. [ASSUMPTION: aktuelle Version beim Anlegen der `pom.xml` prüfen] |
| PostgreSQL | 18 ist die aktuelle Hauptversion laut postgresql.org [ASSUMPTION: gilt nur, wenn Sie den Server neu aufsetzen, siehe OD-3] |
| RabbitMQ | Version offen, hängt am bestehenden Broker, siehe OD-3 |
| Qlik Sense | Client-Managed, Release offen, siehe OD-3 |

## Structural seed and operations

Umgebungen, Deployment, Datensicherung und Betriebsgrenzen sind offen (OD-3 und OD-2). Ein Entity-Relationship-Diagramm folgt, sobald das Eventformat bekannt ist (OD-1), weil Entity-Namen sonst geraten wären.

## Contract index

| Contract | Status | Owning epic | Canonical path |
|---|---|---|---|
| Eventformat (RabbitMQ) | offen, siehe OD-1 | noch keiner | noch keiner |
| Datenbankschema (Tabellen, direkt von Qlik gelesen, AD-1) | offen, hängt an OD-1 | noch keiner | noch keiner |

## Explicitly deferred decisions

Es gibt noch keine Epics. Die Entscheidungen gehören zum ersten Epic für `statistik`, das Sofia anlegt, oder werden geklärt, sobald der Auslöser eintritt.

| Entscheidung | Zuständig | Auslöser zum Wiederaufnehmen |
|---|---|---|
| Tabellenmodell und Idempotenz-Schlüssel | Epic `statistik` | Eventformat bekannt (OD-1) |
| Anzahl der Wiederholungen und Wartezeit vor der Dead-Letter-Queue | Epic `statistik` | Ziele zu Menge und Aktualität bekannt (OD-2) |
| Überwachung und Wiederverarbeitung der Dead-Letter-Queue | Epic `statistik` | Erster Produktivbetrieb geplant |
| Lade- und Aktualisierungsrhythmus der Qlik-App | Epic `qlik` | Aktualitätsziel bekannt (OD-2) |
| Betriebs- und Umgebungsaufbau, Versionen von PostgreSQL und RabbitMQ | Betrieb | Bestehende Infrastruktur geklärt (OD-3) |

## Open questions

- **OD-1 — Eventformat:** Das Format der Statistik-Events ist unbekannt: wer sie sendet, Queue-Namen, Schema und Beispielnachrichten. Status: offen. Wer kann antworten: der Absender der Events oder die Person, die ihn kennt, noch nicht benannt. Blockiert: das Tabellenmodell und die Wahl des Idempotenz-Schlüssels. Unabhängig davon entschieden: Spring Boot 4 mit Java 21 und Maven, PostgreSQL als Speicher, `statistik` besitzt das Schema und verwaltet es mit Liquibase (AD-2), `qlik` liest nur und direkt aus den Tabellen (AD-1).
- **OD-2 — Zahlenbegrenzungen:** Ereignisse pro Sekunde, Datenmenge und gewünschte Aktualität der Qlik-Auswertung sind nicht genannt. Status: offen. Wer kann antworten: das Team. Blockiert: Prüfung jeder Entscheidung gegen numerische Ziele.
- **OD-3 — Bestehende Infrastruktur:** Laufen PostgreSQL, RabbitMQ und der Qlik-Server schon on premise, und in welchen Versionen? Status: offen. Wer kann antworten: die Betriebs- oder Qlik-Administration. Blockiert: die Stack-Tabelle und der Betrieb.