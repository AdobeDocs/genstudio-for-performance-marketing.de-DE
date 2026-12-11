---
name: polish-release-notes
description: 'Editorial Polish Pass for Adobe GenStudio for Performance Marketing - Versionshinweise: Verfeinert nur neu hinzugefügte ### Unterabschnitte unter dem aktuellen ## YYYYY.MM {#latest} -Block in help/user-guide/release-notes.md. Werbeton (Benefit-Forward, energisch, aber genau), 2-3 Sätze pro Absatz, keine prozedurale Anleitung. Behält ExL-Shortcodes und Dokumenten-Links bei.'---

# Versionshinweise zu GenStudio in Polen

**Kanonische Zieldatei:** [help/user-guide/release-notes.md](../../../help/user-guide/release-notes.md)

**Beispiele:** [Beispiele.md](examples.md)

**Drafting-Workflow (Upstream):** [generate-release-notes](../generate-release-notes/SKILL.md)

## Umfang (erforderlich)

Nur **1} polnische Inhalte, die der Benutzer in dieser Runde als** neu hinzugefügt **identifiziert:**

- **In Datei:** `###` Unterabschnitte unter der einzelnen Überschrift `## YYYY.MM {#latest}` in `help/user-guide/release-notes.md`.
- **Bearbeiten Sie nicht** den Seitentitel, den Einführungsabsatz, die Titelzeile oder einen Text unter **früheren Versionshinweisen** (ausblendbare `+++` Blöcke).
- **Bearbeiten Sie nicht** frühere `##` monatliche Blöcke oder bereits vorhandene `###` im selben `{#latest}`-Abschnitt, es sei denn, der Benutzer **fragt explizit**.
- Wenn nicht klar ist, welche `###` neu sind, **fragen** oder **Git-Differenz** / Kontext bearbeiten, bevor die Prosa geändert wird.
- **Eingefügter Inhalt:** NUR Markdown polieren Der/die Benutzende fügt ein, wenn er/sie bestätigt, dass er/sie mit diesen **gleichen** neuen Unterabschnitten übereinstimmt (nicht als im Umfang befindliche Paste behandeln, die nichts damit zu tun haben).

**Minimale Unterschiede beibehalten**: Nur Formulierungs- und Absatzumbrüche - keine Drive-by-Refaktoren an anderer Stelle in der Datei.

## Stimme und Ton

- Schreiben Sie als **Werbetexter** für die Versionshinweise zu Produkten: **kurz**, **scannbar** und **aktiviert** über **neuen Wert** - führen Sie mit Ergebnissen und „Was ist für Sie drin?“, verwenden Sie aussagekräftige Verben und eine Sprache mit klaren Vorteilen.
- **Präzise bleiben:** Keine Ansprüche, die über das hinausgehen, was die Funktion bietet; Übereinstimmung mit Experience League/Adobe-Ton (selbstbewusst und klar, nicht sensationalistisch).
- **Begeisterung erzeugen** mit **spezifischen** Vorteilen und Deltas (was Marketing-Fachleute jetzt tun können, welche Reibungen beseitigt werden können) - kein leerer Hype oder unbegründete Superlative.

## Absatzregeln

- Jeder Absatz: **2-3 Sätze**. **Nie mehr als drei Sätze** in einem Absatz—wenn Sie mehr benötigen, beginnen Sie einen **neuen Absatz**.
- Optional: Wenn ein Absatz in gerenderten Dokumenten bei typischer Zeilenlänge immer noch länger als **~3 Zeilen** ausgeführt wird, bitte weiter aufteilen.

## Nicht hinzufügen

- **Prozeduraler „Anleitung“**-Inhalt: nummerierte Schritte, „Klicken Sie auf **[!UICONTROL …]** dann…“, exemplarische Vorgehensweisen für die vollständige Benutzeroberfläche oder Tutorial-Formulierungen. In den Versionshinweisen sind **die im Lieferumfang enthaltenen** und **Gründe für die Bedeutung** zusammengefasst, nicht praktische Lektionen.
- Inhalte, die gegen [Verbotene Inhalte](../generate-release-notes/SKILL.md#prohibited-content) auf der Generate-Qualifikation verstoßen (keine Jira-Schlüssel, nur interne URLs, Wiki-as-Proof usw.).

## Während der Polnisch-Version entfernen (Versionsplanung)

Entwürfe enthalten manchmal **kursiv gedruckte** Zeilen (`_…_` oder `*…*`) über die **Verfügbarkeit**, z. B. eingeschränkte Veröffentlichung, Summit-Timing, allgemeine Verfügbarkeit, breiterer Rollout oder Beta **Windows**. Diese Sprache gehört in die **Versionsverwaltung** und nicht in die kundenorientierten Hinweise für diese Seite.

- **Entfernen Sie vollständig** diese **Kursiv** Zeilen oder **Kursiv nachgestellten Klauseln**, wenn ihr **primärer Zweck** der Zeitplan- oder Rollout-Status ist (einschließlich **GA**, **eingeschränkte Version**, **Summit** oder Ähnliches).
- **Entfernen Sie keine** gewöhnlichen (nicht kursiven) Sätze, die das Produktverhalten beschreiben - nur eine Planungskopie, die als Haftungsausschluss in **Kursiv** festgelegt wurde.
- **Behalten** den **[!BADGE Beta]**-Block bei, wenn die Funktion Beta ist. Das Badge ist das unterstützte Muster für Beta, keine separate kursive Planungszeile.
- Nach dem Entfernen **die umgebende Prosa anziehen**, wenn ein Absatz jetzt unangenehm beginnt oder endet. Die entfernten Kursivformatierungen dürfen nicht durch neue Sätze ersetzt werden, es sei denn, der/die Benutzende fragt ausdrücklich danach.

## Beibehalten (nicht abstreifen oder strukturell neu schreiben)

- `[!DNL …]`, `[!UICONTROL …]`, `[!BADGE …]` und andere ExL-Shortcodes.
- Vorhandene **relative** Dokumentations-Links und Ankermuster: `[phrase](/help/...)` auf aussagekräftigem Ankertext.
- Das Beta-Badge blockiert genau wie in den [Beispielen für Generate-Release-Notes](../generate-release-notes/examples.md) verwendet.

## Workflow-Checkliste

1. [ ] **bestätigen, welche** `###` unter `## … {#latest}` im Umfang sind (neu in dieser Runde).
2. [ ] Für jede(n) im Umfang `###` enthaltene Kopie pro [Stimme und Ton](#voice-and-tone) und [Absatzregeln](#paragraph-rules) straffen.
3. [ ] Alle **Anleitungen** entfernen oder kürzen; **Benutzerergebnisse** beibehalten.
4. [ ] Planung und Verfügbarkeit von **Kursiv (oder kursiv formatiert) entfernen** Zeilen pro [Während der Aktualisierung entfernen (Versionsplanung)](#remove-during-polish-release-scheduling).
5. [ ] Überprüfen Sie, ob Links und Shortcodes weiterhin gültig sind. Führen Sie einen Schnellscan für interne IDs oder gesperrte Muster gemäß [Qualitätsprüfungen](#quality-checks) durch.

## Qualitätskontrollen

- [ ] Nur die vereinbarten **neuen** `###` Blöcke unter `{#latest}` geändert; Archive und ältere Monate unberührt.
- [ ] Keine neuen IDs im Jira-Stil, keine internen Wiki-URLs oder „Ticket anzeigen“-Sprache.
- [ ] Keine **NUR-Zeitplan** Kursiv-Haftungsausschlüsse (allgemein verfügbar, eingeschränkte Version, Summit-Rollout usw.) In den polierten `{#latest}` Unterabschnitten bleiben - diese wurden pro [Entfernen während der Optimierung (Release Scheduling)](#remove-during-polish-release-scheduling) entfernt. Beta-Badge-Blöcke sind, sofern zutreffend, in Ordnung.
- [ ] Absätze sind jeweils **2-3 Sätze** (maximal drei Sätze pro Absatz).
- [ ] Kopie bleibt **sachlich** und mit der beschriebenen Funktion abgestimmt.

## Weitere Ressourcen

- [Beispiele.md](examples.md) — vor/nach Mustern.
- [generate-release-notes](../generate-release-notes/SKILL.md) — Entwurf, Archivierung, Beta-Abzeichen, Verknüpfung.
source-git-commit: ee2875f35035e23e2577adbde5f408702b77d233
workflow-type: tm+mt
source-wordcount: 680
ht-degree: 0%
---
