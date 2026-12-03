---
title: Anzeigennamen generieren
description: Erfahren Sie, wie Sie Namensvorlagen konfigurieren, konsistente Anzeigenamen generieren und Namen überprüfen oder anpassen können, bevor Sie Anzeigen an Ihre unterstützten Aktivierungsplattformen senden.
role: User
source-git-commit: ebcabe360365478cdfcd52497049c2678c531810
workflow-type: tm+mt
source-wordcount: '1872'
ht-degree: 1%
---

# Anzeigennamen generieren

Die automatisierte Anzeigenbenennung in [!DNL GenStudio for Performance Marketing] hilft Ihnen bei der Aktivierung von Anzeigen, die Namenskonventionen Ihrer Organisation zu befolgen. Konsistente Namen unterstützen Leistungsberichte, Attribution und die Abstimmung der Ausgaben.

Eine Benennungsvorlage definiert die Teile eines Anzeigenamens und ihre Reihenfolge. Zu den Beispielteilen gehören das Produkt, die Kampagne und der Markt. Um eine Vorlage zu erstellen, laden Sie eine Excel-Datei hoch, die die Namenskonvention Ihres Unternehmens beschreibt.

Verwenden Sie die Vorlage, um Namen aus Informationen zu jedem Erlebnis zu generieren, z. B. zu seinem Produkt oder seiner Kampagne. Überprüfen und korrigieren Sie die Ergebnisse, bevor Sie Ihre Anzeigen senden. Die endgültigen Namen werden als Anzeigenamen an jede Zielplattform gesendet.

## Voraussetzungen

Sie müssen eine Vorlage nur einmal einrichten. Wenn Ihrem aktuellen Projekt bereits eine Vorlage zugewiesen ist, gehen Sie direkt zu [Namen für eine Aktivierung generieren](#generate-names-for-an-activation).

Erstellen Sie andernfalls eine Vorlage und bitten Sie einen System-Manager, sie [Ihren Plattformen zuzuweisen](#assign-a-template-to-platforms). Jedes Projekt kann eine andere Standardvorlage für dieselbe Plattform haben.

Bereiten Sie für die Vorlageneinrichtung eine Excel-Datei mit höchstens 3 MB und nur einem Blatt vor. CSV-Dateien werden nicht unterstützt. Beschreiben Sie die Namenskonvention für einzelne Anzeigen, nicht für Kampagnen oder Anzeigengruppen.

Listen Sie die Felder in der erforderlichen Reihenfolge auf. Geben Sie für jedes Feld die zulässigen Werte, die entsprechenden Codes und Anweisungen zur Auswahl eines Werts an. Beispielsweise verwendet die Option `Image` für das Feld `format` den Code `IMG` im Namen.

Laden Sie für eine Beispielstruktur das Beispiel für die [WKND-Meta-Namenskonvention (Excel)](assets/wknd-meta-naming-convention.xlsx) herunter. Die Datei definiert Felder und Beispielwerte für Produkt, Kampagne, Markt und andere Teile eines Anzeigenamens.

Ersetzen Sie die Beispielwerte und Regeln durch die Konvention Ihres Unternehmens, bevor Sie die Datei für Ihre eigenen Aktivierungen verwenden. Die Plattformwerte des Beispiels veranschaulichen Namensoptionen, keine Liste unterstützter Aktivierungsziele.

## Benennungsvorlage erstellen

Erstellen Sie eine Vorlage aus Ihrer vorhandenen Namenskonventionsdatei und überprüfen Sie dann die extrahierte Struktur, bevor Sie sie verwenden.

1. Öffnen Sie das Projekt, in dem Sie die Vorlage verwenden möchten.
1. Wechseln Sie zu **[!UICONTROL Mehr]** > **[!UICONTROL Einstellungen]**.
1. Select **[!UICONTROL Einrichten]** neben **[!UICONTROL Anzeigenamenvorlage]**.

   Wenn bereits Vorlagen vorhanden sind, öffnen Sie **[!UICONTROL Anzeigenamenvorlage]** und wählen Sie dann **[!UICONTROL Vorlage erstellen]** aus.

   In den Einstellungen wird **[!UICONTROL Einrichten]** neben **[!UICONTROL Anzeigenamenvorlage]** angezeigt:

   ![Bereich der Anzeigenamenvorlage in Einstellungen mit einer Schaltfläche „Einrichten“.](images/ad-naming-01-settings.png)

1. Select **[!UICONTROL Select-Datei]** im Dialogfeld **[!UICONTROL Datei hochladen]**.
1. Wählen Sie Ihre Excel-Datei.

   Alternativ können Sie die Datei in den Upload-Bereich ziehen. Während **[!UICONTROL Ihre Tabelle wird analysiert…]** angezeigt wird, werden die Felder und Werte Ihrer Vorlage zugeordnet. Warten Sie einige Minuten, bis die Analyse abgeschlossen ist.

1. Überprüfen Sie die Felder, zulässigen Werte und die **[!UICONTROL Vorschau des Anzeigenamens]**.

   Die Vorschau verwendet Beispielwerte, nicht die Details einer bestimmten Anzeige.

   Der Editor zeigt die Vorschau, das Trennzeichen, die sortierten Felder, die Regeln und den Plattformselektor der extrahierten Vorlage an:

   ![Benennen des Vorlagen-Editors mit einer Vorschau des Anzeigenamens, Unterstrichtrennzeichen, 12 sortierten Feldern, Vorlagenregeln, bevorzugten Plattformen und Steuerelementen zum Speichern und Abbrechen.](images/ad-naming-04-template-editor.png)

1. Wählen Sie **[!UICONTROL Speichern]** aus.

Dateien mit mehr als 3 MB, nicht unterstützte Dateitypen und leere Dateien zeigen einen Fehler an, ohne vorhandene Vorlagen oder Plattformzuweisungen zu ändern.

## Anpassen einer Vorlage

Bearbeiten Sie eine gespeicherte Vorlage, um ihren Namen, ihre Felder, ihr Trennzeichen oder ihre Regeln anzupassen.

1. Wechseln Sie zu **[!UICONTROL Mehr]** > **[!UICONTROL Einstellungen]** > **[!UICONTROL Anzeigenamenvorlage]**.
1. Öffnen Sie das Dreipunkt-Menü neben Ihrer Vorlage.
1. Wählen Sie **[!UICONTROL Bearbeiten]** aus.
1. Um die Vorlage umzubenennen, klicken Sie auf das Stiftsymbol neben dem Titel.
1. Setzen Sie das **[!UICONTROL Feldtrennzeichen]** auf das Zeichen, das die Teile des Namens trennt, z. B. einen Unterstrich (`_`).
1. Ziehen Sie die Felder in die gewünschte Reihenfolge.

   Verwenden Sie **[!UICONTROL Feld hinzufügen]** oder das Papierkorbsymbol eines Felds, wenn Sie ändern müssen, welche Felder enthalten sind.

1. Um die Einstellungen eines Felds zu öffnen, klicken Sie auf sein Stiftsymbol.
1. Überprüfen Sie **[!UICONTROL Typ]** und **[!UICONTROL Name]** im Dialogfeld **[!UICONTROL Feld bearbeiten]**.

   Verwenden Sie **[!UICONTROL Dropdown]** für ein Feld mit vordefinierten Auswahlmöglichkeiten oder **[!UICONTROL freien Text]** für einen von Ihnen eingegebenen Wert.

1. Für ein Dropdown-Feld überprüfen Sie **[!UICONTROL Optionen]** und **[!UICONTROL Code]**.

   **[!UICONTROL Optionen]** enthält die lesbaren Auswahlmöglichkeiten. **[!UICONTROL Code]** enthält die entsprechenden Werte, die im Anzeigenamen verwendet werden. Beispielsweise verwendet die Option `Image` den Code `IMG`.

   Um eine Auswahl hinzuzufügen, wählen Sie **[!UICONTROL Option hinzufügen]**. Um eine Auswahl zu entfernen, klicken Sie auf das entsprechende Minussymbol. Doppelte Werte in einem Feld sind nicht zulässig.

1. Geben Sie alle **[!UICONTROL Feldregeln]** ein, die zum Auswählen oder Formatieren des Werts dieses Felds erforderlich sind.

   Für das Freitextfeld `creativeVersion` geben Sie diese Beispielregel ein: `Use the experience name as a starting value, with spaces removed.`

   ![Bearbeiten Sie ein Felddialogfeld, wobei als Typ „Freier Text“ festgelegt ist, als Name „creativeVersion“ festgelegt ist, die Beispielregel zur Verwendung des Erlebnisnamens mit entfernten Leerzeichen und eine Schaltfläche „Speichern“.](images/ad-naming-06-free-text-field.png)

1. Select **[!UICONTROL Speichern]** im Felddialogfeld.

   Wiederholen Sie die Feldüberprüfung für alle anderen Felder, die geändert werden müssen.

1. Geben Sie alle **[!UICONTROL Vorlagenregeln]** ein, die für den gesamten Namen gelten.

   Geben Sie beispielsweise `Remove spaces from Product and Campaign values.` ein.

1. Select **[!UICONTROL Speichern]** oben auf der Seite.

Die Vorschau zeigt die aktualisierte Feldreihenfolge und das Trennzeichen an. Öffnen Sie die Vorlage erneut, um Ihre gespeicherten Änderungen zu überprüfen.

Der Feldeditor zeigt, wie lesbare Optionen den Codes zugeordnet werden, die in generierten Namen enthalten sind:

![Bearbeiten Sie ein Felddialogfeld mit den Formatoptionen „Bild“, „Video“, „Karussell“ und &quot;HTML5“ sowie den zugehörigen Codes.](images/ad-name-field-options-codes.png)

## Zuweisen einer Vorlage zu Plattformen

System Manager legen die Standardvorlage für jede Plattform innerhalb eines Projekts fest. Wenn Sie kein System Manager sind, bitten Sie einen, dieses Verfahren abzuschließen.

1. Öffnen Sie das Projekt, dessen Plattform-Standardeinstellungen Sie festlegen möchten.
1. Wechseln Sie zu **[!UICONTROL Mehr]** > **[!UICONTROL Einstellungen]** > **[!UICONTROL Anzeigenamenvorlage]**.
1. Öffnen Sie das Dreipunkt-Menü neben Ihrer Vorlage.
1. Wählen Sie **[!UICONTROL Bearbeiten]** aus.
1. Select: Eine oder mehrere Plattformen unter **[!UICONTROL Bevorzugte Plattformen]** unten im Editor.
1. Wählen Sie **[!UICONTROL Speichern]** aus.

Jede Plattform verfügt über eine Standardvorlage pro Projekt. Sie können dieselbe Vorlage mehreren Plattformen zuweisen.

Vorlagen stehen zur Anzeige und Bearbeitung in verschiedenen Projekten zur Verfügung. Sie können Platform-Zuweisungen jedoch nur in Ihrem aktuellen Projekt ändern.

Wenn Sie den Standard einer Plattform ersetzen, wird weder die vorherige Vorlage gelöscht noch werden die Zuweisungen anderer Projekte geändert.

Das folgende Beispiel zeigt die Vorschau der Vorlage, die Reihenfolge der Felder, die Regeln und **[!UICONTROL Bevorzugte Plattformen]**, wobei Meta Ads ausgewählt ist:

![Der WKND-Vorlageneditor mit einem Unterstrichtrennzeichen, 12 Feldern mit Anzeigenamen, Vorlagenregeln und Meta Ads wurde unter „Bevorzugte Plattformen“ ausgewählt.](images/ad-name-template-editor.png)

## Generieren von Namen für eine Aktivierung

Bereiten Sie die Aktivierung vor, bevor Sie Namen generieren. Die Metadaten der einzelnen Erlebnisse enthalten Informationen wie die Kampagne, das Produkt oder die Rolle. Vergewissern Sie sich, dass die Metadaten die Werte enthalten, die Ihre Vorlage benötigt. Siehe [Aktivierungs-Workflow](create-activation.md) für Hilfe bei der Vorbereitung einer Aktivierung.

Wenn Sie zum ersten Mal eine Aktivierung erstellen, hängt der ursprüngliche Name jeder Anzeige von der Vorlagenzuweisung für die Plattform ab:

| Platform-Setup | Anfänglicher Anzeigenname |
| --- | --- |
| Dem aktuellen Projekt wird eine Namensvorlage zugewiesen. | Leere Vorlagenfelder werden als Platzhalter angezeigt, z. B. `[market]_[year]`. Die Namen werden erst generiert, nachdem Sie **[!UICONTROL Anzeigenamen generieren]** ausgewählt haben. |
| Im aktuellen Projekt ist keine Benennungsvorlage zugewiesen. | Die Anzeige verwendet den Namen ihres Erlebnisses. Bei der Namenserstellung bleibt dieser Name unverändert. |

1. Öffnen Sie **[!UICONTROL Aktivieren]** im gewünschten Projekt.
1. Hinzufügen von Erlebnissen zu einer Aktivierung.
1. Schließen Sie die Plattform-Einrichtung und alle erforderlichen Informationen ab, einschließlich Kopie, call-to-action (CTA) und Website-URL.
1. Vergewissern Sie sich, dass die Erlebnisse über die Metadaten verfügen, die von Ihrer Namenskonvention benötigt werden.
1. Select **[!UICONTROL Anzeigenamen generieren]** über der Aktivierungstabelle.

   Warten Sie, bis **[!UICONTROL die Erstellung von Anzeigenamen]** abgeschlossen ist, bevor Sie die Ergebnisse überprüfen.

1. Überprüfen Sie die Spalte **[!UICONTROL Anzeigename]**.

   Das Beispiel zeigt **[!UICONTROL Anzeigenamen generieren]**, Zeilen, die als **[!UICONTROL Aktivierungsbereit]** markiert sind, und **[!UICONTROL An Plattformen senden]**. Die angezeigten Anzeigenamen werden abgeschnitten.

   ![Aktivierungstabelle mit vier Meta-Bildanzeigen, die als „Bereit zum Aktivieren und Generieren des Anzeigenamens und zum Senden an Plattformsteuerelemente“ markiert sind.](images/ad-naming-11-ready-to-activate.png)

Die Generierung gilt für alle Anzeigen auf Plattformen mit einer zugewiesenen Vorlage, mit Ausnahme von Anzeigen mit [Überschreibungen benutzerdefinierter Namen](#use-a-custom-ad-name). Beim Öffnen der Tabelle werden die Namen nicht automatisch generiert.

Für Plattformen ohne zugewiesene Vorlage bearbeiten Sie die erlebnisbasierten Anzeigenamen nach Bedarf manuell.

Wenn keine Plattformen Vorlagen zugewiesen haben, werden keine Namen generiert.

## Korrigieren eines einzelnen Anzeigenamens

Überprüfen Sie die generierten Namen, bevor Sie Ihre Anzeigen senden. Alle Felder, die nach der Generierung leer bleiben, werden als hervorgehobene Platzhalter angezeigt, z. B. `[market]`. Die betroffenen Anzeigen zeigen an, dass **[!UICONTROL beachtet werden muss]**.

Um Namen zu finden, die korrigiert werden müssen, suchen Sie in der Aktivierungstabelle nach hervorgehobenen Platzhaltern und **[!UICONTROL Status, die Aufmerksamkeit erfordern]**:

![Aktivierungstabelle mit einer Warnung wegen fehlender Werte, hervorgehobenen Market-Platzhaltern in der Spalte Anzeigename und Erfordert einen Wartungsstatus.](images/ad-names-missing-values.png)

1. Select : Die Zeile der Anzeige in der Aktivierungstabelle.
1. Select **[!UICONTROL Anzeigenamen bearbeiten]**.
1. Aktualisieren Sie die entsprechenden Dropdown-Listen oder Textfelder.
1. Wählen Sie **[!UICONTROL Speichern]** aus.

Wenn beispielsweise `market` keinen Wert hat, geben Sie den entsprechenden Markt ein, der `[market]` im Namen ersetzen soll, oder wählen Sie ihn aus.

Überprüfen Sie den aktualisierten Namen entsprechend Ihrer Konvention.

## Mögliche doppelte Namen auflösen

Identische Anzeigenamen auf derselben Plattform werden als potenzielle Duplikate gekennzeichnet.

1. Select ist eine der betroffenen Anzeigen.
1. Select **[!UICONTROL Anzeigenamen bearbeiten]**.
1. Ändern Sie den Namen, sodass die beiden Namen unterschiedlich sind.
1. Wählen Sie **[!UICONTROL Speichern]** aus.

Der Warnhinweis „potenzielle Duplikate“ wird gelöscht, nachdem die Namen geändert wurden.

## Mehrere Anzeigennamen bearbeiten {#edit-several-ad-names-at-once}

Verwenden Sie die Massenbearbeitung, um eine gemeinsame Korrektur anzuwenden und gleichzeitig Werte beizubehalten, die sich zwischen Anzeigen unterscheiden.

1. Select verwendet die Anzeigen mit ihren Zeilen-Kontrollkästchen.
1. Select **[!UICONTROL Anzeigenamen bearbeiten]** in der Auswahlsymbolleiste.
1. Nur Felder ändern, die in allen ausgewählten Anzeigen denselben Wert benötigen.

   **[!UICONTROL Gemischte Werte]** bedeutet, dass die ausgewählten Anzeigen derzeit unterschiedliche Werte für ein Feld aufweisen. Lassen Sie dieses Feld unberührt, um den Wert jeder Anzeige zu erhalten.

1. Wählen Sie **[!UICONTROL Speichern]** aus.
1. Überprüfen Sie die aktualisierten Namen auf Genauigkeit und mögliche Duplikate.

Nur ausgewählte Anzeigen werden aktualisiert. Nicht ausgewählte Anzeigen bleiben unverändert.

Der Bulk Editor zeigt **[!UICONTROL gemischte Werte]** für Felder an, die sich in den ausgewählten Anzeigen unterscheiden:

![Details zum Dialogfeld „4 Anzeigenamen bearbeiten“, in dem gemischte Werte für Produkt, Kampagne, CreativeVersion und Persona angezeigt werden.](images/ad-names-bulk-edit.png)

Wenn Sie beispielsweise nur die Rolle von `OutdoorBeginners` in `Adventurers` ändern, bleiben die verschiedenen Produkte erhalten. Diese gekürzten Namen veranschaulichen die Änderung:

| Vorher | Nachher |
| --- | --- |
| `WKND_TrailBag_OutdoorBeginners` | `WKND_TrailBag_Adventurers` |
| `WKND_RiosShirt_OutdoorBeginners` | `WKND_RiosShirt_Adventurers` |

## Verwenden eines benutzerdefinierten Anzeigenamens

Verwenden Sie eine Überschreibung, um den gesamten generierten Namen durch einen benutzerdefinierten Namen zu ersetzen, anstatt einzelne Vorlagenfelder zu bearbeiten.

1. Select - Die Zeile der Anzeige.
1. Select **[!UICONTROL Anzeigenamen bearbeiten]**.
1. **[!UICONTROL Anzeigenamen überschreiben]**.
1. Geben Sie den benutzerdefinierten Namen ein.
1. Wählen Sie **[!UICONTROL Speichern]** aus.

Der benutzerdefinierte Name bleibt unverändert, wenn Sie erneut Namen generieren.

Wenn die Überschreibung aktiviert ist, bearbeiten Sie den vollständigen Namen anstelle der einzelnen Vorlagenfelder:

![Das Dialogfeld „Anzeigenamen bearbeiten“ mit aktiviertem „Anzeigenamen überschreiben“ und dem vollständigen WKND-Anzeigenamen, der zur Bearbeitung verfügbar ist.](images/ad-name-override.png)

Gehen Sie wie folgt vor, um zur vorlagenbasierten Benennung zurückzukehren:

1. **[!UICONTROL Anzeigenamen bearbeiten]** für die Anzeige öffnen.
1. **[!UICONTROL Anzeigenamen überschreiben]**.
1. Wählen Sie **[!UICONTROL Speichern]** aus.
1. Select **[!UICONTROL Anzeigenamen generieren]** über der Aktivierungstabelle.

Diese Aktion generiert auch Namen für andere Anzeigen in der Tabelle, denen eine Vorlage zugewiesen ist und die keinen benutzerdefinierten Namen überschreiben.

## Auf Vorlagenänderungen reagieren

Beim Bearbeiten einer Aktivierungstabelle wird eine Warnung angezeigt, wenn eine von ihr verwendete Vorlage geändert wurde oder gelöscht wurde.

Wenn sich die Vorlage geändert hat, überprüfen Sie die aktualisierte Vorlage, bevor Sie Namen neu generieren. Select **[!UICONTROL Anzeigenamen generieren]**, um ihn anzuwenden.

Wenn die Vorlage gelöscht wurde oder Sie einen Ersatz benötigen, führen Sie die folgenden Schritte aus:

1. Bitten Sie einen Systemmanager, der betroffenen Plattform im selben Projekt eine Ersatzvorlage zuzuweisen.
1. Zurück zur Aktivierungstabelle.
1. Select **[!UICONTROL Anzeigenamen generieren]**.
1. Überprüfen Sie die aktualisierten Namen.

Namen mit aktivierten Überschreibungen bleiben während der Regenerierung unverändert.

## Anzeigen an Plattformen senden

Überprüfen Sie Ihre endgültigen Namen und adressieren Sie nicht aufgelöste Felder, potenzielle Duplikate und andere **[!UICONTROL Probleme, die behandelt werden müssen]**, bevor Sie Anzeigen senden.

Wenn die Aktivierung fertig ist, wählen Sie **[!UICONTROL An Plattformen senden]** aus.

[!DNL GenStudio for Performance Marketing] sendet den endgültigen Namen jeder Anzeige als Anzeigenamen an die Zielplattform. Der gesendete Name enthält alle Änderungen an Vorlagenfeldern oder Überschreibungen benutzerdefinierter Namen. Die Anzeigenamen auf der Plattform stimmen genau mit den endgültigen Namen überein, die Sie geprüft haben.

Bei Anzeigezielen wie Innovid werden Namen als kreative Namen angezeigt.
