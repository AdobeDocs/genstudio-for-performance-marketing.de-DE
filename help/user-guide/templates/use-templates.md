---
title: Arbeiten mit Vorlagen
description: Erfahren Sie, wie Sie Vorlagen effektiv verwenden können, um Ihren Kreativprozess in Adobe GenStudio for Performance Marketing zu optimieren.
level: Intermediate
role: Developer
feature: Media Templates
exl-id: 7705bb79-19ca-4c16-8f8b-95bf8687e96d
TQID: 'https://experienceleague.adobe.com/kXXSni5VZMFH615A-Re1-QjLooEyfXcMwVBwXnxp58s'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: e65b668e-f73f-400b-be97-cb6a0ed5e208
    internal-label: Media templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1696'
ht-degree: 2%
---
# Arbeiten mit Vorlagen

Wenn die projektbasierte Zugriffssteuerung aktiviert ist, [wählen Sie Ihr Projekt aus](/help/user-guide/work-with-projects.md) und überprüfen Sie, ob die erforderliche Vorlage verfügbar ist, bevor Sie ein Erlebnis erstellen. Gehen Sie nicht davon aus, dass eine freigegebene Vorlage dem aktiven Projekt gehört oder dass ein Wechsel in ein anderes Projekt die Freigabe ändert.

GenStudio for Performance Marketing ermöglicht es Inhaltserstellern, mit _Vorlagen_ schnell konsistente markeninterne Marketing-Inhalte zu erstellen. Eine Vorlage reduziert den Zeit- und Arbeitsaufwand für die Erstellung neuer Inhalte erheblich, indem sie einen Ausgangspunkt bereitstellt, der vorkonfigurierte Layouts und Design-Elemente umfasst. Laden Sie zunächst eine benutzerdefinierte Vorlage in [!DNL Content] hoch oder verwenden Sie eine Einstiegsvorlage in [!DNL Create]. [Einstiegsvorlagen](/help/user-guide/templates/starter-templates.md) bieten eine schnelle Möglichkeit, mit einem Standarddesign zu beginnen, während Sie mit einer benutzerdefinierten Vorlage Ihre einzigartigen Designs und Layouts verwenden können.

GenStudio for Performance Marketing unterstützt zwar nicht die direkte Erstellung von Vorlagen innerhalb des Programms, aber Sie können Vorlagen einfach mit gängigen Design-Tools wie Adobe InDesign, Illustrator oder Express entwerfen und vorbereiten. Sobald Ihr Design abgeschlossen ist, können Sie es für die Verwendung in GenStudio for Performance Marketing anpassen. Beginnen Sie mit der Verwendung von Vorlagen, indem Sie die folgenden Schritte ausführen:

1. **Vorlage entwerfen**: Verwenden Sie Ihr bevorzugtes Design-Tool, um das visuelle Layout Ihrer [Vorlage mit Elementen](#template-elements) wie Preheader, Überschrift, Hauptteil, CTA, Bildern und Fußzeile zu erstellen.

2. **Vorlage codieren**: Konvertieren Sie Ihr Design in HTML und Inline-CSS, um sicherzustellen, dass es geräteübergreifend sauber und responsiv ist. Beachten Sie die [Richtlinien für Barrierefreiheit](accessibility-for-templates.md), um Ihre maximal vorgesehene Zielgruppe zu erreichen.

3. **Vorbereiten auf GenStudio for Performance Marketing**: Passen Sie Ihre HTML-Vorlage mithilfe der Handlebars-Vorlagensprache an. Fügen Sie Platzhalter ein, um anzugeben, wo GenStudio for Performance Marketing Inhalte dynamisch generieren soll. Siehe [Anpassen einer Vorlage](customize-template.md) für GenStudio for Performance Marketing.

Wenn Sie diese Schritte befolgen, können Sie professionelle und effektive Vorlagen erstellen, die für die Verwendung in GenStudio for Performance Marketing bereit sind, sodass Sie Markeninhalte schnell und effizient erstellen können.

## Vorlagenelemente

Eine Vorlage ist ein Satz von Anweisungen, die mit HTML und Inline-CSS definiert werden und zur Erstellung von E-Mails, Social-Media-Anzeigen oder Display-Anzeigen verwendet werden können. Vorlagenelemente stellen die Struktur für die Inhaltserstellung bereit.

Im Folgenden finden Sie eine Liste der in Vorlagen verwendeten Elemente und einige Details zu ihren Eigenschaften:

| **Element** | **Kanal** | **Beschreibung** |
|----------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Preheader** | E-Mail | Eine sekundäre Betreffzeile in einer E-Mail, die normalerweise zwischen 40 und 50 Zeichen umfasst, wodurch die Haupt-Betreffzeile erweitert wird. Er wird im Posteingang neben dem Betreff angezeigt, bevor die E-Mail geöffnet wird. |
| **Kopfzeile** | E-Mail | Der obere Abschnitt der E-Mail, den der Empfänger beim Öffnen der E-Mail sieht, gibt den Ton an und liefert Kontext für den enthaltenen Inhalt. |
| **Überschrift** | Meta-Anzeigen, Banner- und Display-Anzeigen, LinkedIn | Der erste Inhalt, den der Empfänger sieht, sollte verlockend sein, um Interesse zu wecken. |
| **Unterüberschrift** | E-Mail-, Banner- und Display-Anzeigen | Ein zweites Textelement, das die Überschrift unterstützt. Er ist in der Regel kurz gehalten und so konzipiert, dass er die Hauptüberschrift ergänzt und die Aufmerksamkeit des Lesers weiter in den Inhalt lenkt. |
| **Einführungstext** | LinkedIn | Die primäre Nachricht übermittelt die Kernnachricht, ähnlich der Textkörper-Kopie. Es kann bis zu 150 Zeichen verwenden, einschließlich Leerzeichen, maximal vier Emojis und Satzzeichen. |
| **Text** | E-Mail-, Meta-, Banner- und Display-Anzeigen | Der Haupttext der Anzeige vermittelt die Kernbotschaft. Es sollte ansprechend, informativ und überzeugend sein, um die gewünschte Aktion aus dem Publikum zu fördern. |
| **Aktionsaufforderung** | E-Mail-, Meta-, Banner- und Display-Anzeigen, LinkedIn | Bei einer call-to-action-Schaltfläche werden eine Phrase und ein Link verwendet, um den Empfänger zu einer bestimmten Aktion zu ermutigen, z. B. zum Klicken auf einen Link oder zum Tätigen eines Kaufs. |
| **Bilder** | E-Mail-, Meta-, Banner- und Display-Anzeigen, LinkedIn | Verbessern Sie die visuelle Attraktivität, teilen Sie Text auf und unterstützen Sie die Botschaft. Bilder sollten von hoher Qualität und auffällig sein. |
| **Fußzeile** | E-Mail | Der untere Abschnitt der E-Mail enthält zusätzliche Inhalte wie Kontaktdaten, Social-Media-Links, Haftungsausschlüsse und Abmeldeoptionen. |
| **Textüberlagerung** | Meta-Anzeige | Text, der auf einem Bild platziert wird, um die Überschrift und den Hauptteil des Inhalts zu unterstützen und zu verbessern. |

>[!TIP]
>
>Die von GenStudio for Performance Marketing unterstützten [erkannten Feldnamen](customize-template.md#recognized-field-names) für Vorlagen jedes Kanaltyps anzeigen.

## Vorlage anpassen

Sie [passen Ihre Vorlage](customize-template.md) für die Verwendung in GenStudio for Performance Marketing an, indem Sie Platzhalter oder Felder für Inhalte einfügen, die die generative KI zum Einfügen von Inhalten verwendet. GenStudio for Performance Marketing erkennt bestimmte Felder, z. B. das Feld `body`, und hält sich an die für die ausgewählte Marke konfigurierten Kanalrichtlinien.

>[!TIP]
>
>Befolgen Sie die [Richtlinien für Barrierefreiheit](accessibility-for-templates.md) und [Best Practices](/help/user-guide/templates/best-practices-for-templates.md), damit Sie mehr Ihrer Zielgruppe erreichen und ein optimales Erlebnis bieten können.

## Verwalten von Vorlagen

Der _[!DNL Templates]_-Katalog zeigt Ihr Inventar von Vorlagen an, die zum Generieren von Erlebnissen in GenStudio for Performance Marketing angepasst wurden.

### Vorlagen suchen

Jede [!DNL Content]-Ansicht bietet Filteroptionen, um Ihre Suche nach dem idealen Asset, Erlebnis oder der Vorlage einzugrenzen. Es gibt Filter, die auf [Richtlinien](/help/user-guide/guidelines/overview.md), [Schlüsselwörtern](../content/asset-details.md#user-defined-metadata) und [Attributkategorien](/help/user-guide/insights/attributes.md#categories) basieren, um Suchergebnisse einzugrenzen.

Beispielsweise können Sie eine Vorlage eines bestimmten Kanaltyps oder Seitenverhältnisses suchen, der von Ihnen erstellt wurde:

- **[!UICONTROL Erstellt von]**: Begrenzt die Liste _[!UICONTROL Vorlagen]_, um nur die von Ihnen oder einer bestimmten Person erstellten Vorlagen anzuzeigen.
- **[!UICONTROL Seitenverhältnis]**: Begrenzt die Liste _[!UICONTROL Vorlagen]_, um Vorlagen anzuzeigen, die für ein bestimmtes Seitenverhältnis entwickelt wurden.

Im Folgenden sehen Sie die Filterung nach Kanaltyp, z. B. E-Mail, Display-Anzeigen, Meta-Anzeigen und LinkedIn-Anzeigen.

![Liste der Inhaltsvorlagen](/help/assets/content-templates-filter.png "LinkedIn-Vorlagen durchsuchen"){width="650" zoomable="yes"}

Die Vorlagensuchfunktion ist während der [!UICONTROL Erstellung] verfügbar, wenn eine Vorlage für eigene oder bezahlte Medien ausgewählt wird. Wenn bestimmte Filteroptionen nicht sichtbar sind, bedeutet dies, dass keine Vorlagen im Repository den entsprechenden Metadatenkriterien entsprechen. Stellen Sie sicher, dass Vorlagen ordnungsgemäß mit Metadaten getaggt sind, damit sie über diese Filter auffindbar sind.

### Vorlage hinzufügen

Bevor Sie eine Vorlage hochladen, stellen Sie sicher, dass sie vollständig vorbereitet und für die Verwendung in GenStudio for Performance Marketing bereit ist, indem Sie die Anleitungen in [Anpassen von Vorlagen](customize-template.md) befolgen.

**So fügen Sie eine Vorlage hinzu**:

1. Wählen Sie in _[!DNL Content]_&#x200B;den Abschnitt **[!UICONTROL HTML-Vorlagen]**&#x200B;in der oberen Leiste aus.

1. Klicken Sie auf **[!UICONTROL + Vorlage hinzufügen]**.

1. Wählen Sie im Bereich _[!UICONTROL Genehmigte Vorlage hinzufügen]_ den Vorlagentyp aus. Suchen Sie dann nach der HTML-Vorlagendatei oder ziehen Sie die HTML-Vorlagendatei in den Ablagebereich. Klicken Sie auf **[!UICONTROL Weiter]**.

   ![Vorlagentypen im Fensterbereich](/help/assets/template-choose-type.png){width="500" zoomable="yes"}

1. Überprüfen Sie im Bereich _[!UICONTROL Erkannte Felder überprüfen]_ die Felder. Vergewissern Sie sich, dass Sie die richtige Vorlage verwenden und dass alle Details erwartungsgemäß sind.

   >[!TIP]
   >
   >Wenn die Details in der Vorlage nicht korrekt sind, klicken Sie auf **[!UICONTROL Zurück]** und kehren Sie zum vorherigen Schritt zurück. Laden Sie die korrigierte Vorlagendatei hoch. Oder verwenden Sie den [Vorlagen-Code-Editor](/help/user-guide/templates/code-editor.md), um einfache Korrekturen vorzunehmen.

1. Überprüfen Sie die automatisch erkannten Felder. In der Vorschau-/Code-Ansicht mit zwei Bereichen zeigt das linke Bedienfeld eine Live-Vorschau der Vorlage mit farblich hervorgehobenen erkannten Bereichen an.In der rechten Seitenleiste wird die Feldliste aller erkannten Felder mit dem aktuellen Slot-Status angezeigt. Felder werden mit Handlebars-Notation versehen (z. B. `{{headline}}`, `{{body}}`, `{{image}}`), die in der Registerkarte „Code“ sichtbar ist.

   Beispielvorschau für eine E-Mail-Vorlage:

   ![Vorschaufelder erkannt](/help/assets/template-detected-fields.png){width="650" zoomable="yes"}

1. Wenn ein Bereich nicht automatisch erkannt wurde, bewegen Sie den Mauszeiger im Vorschaubereich darüber, um die Funktion **Mauszeiger auf Tag** anzuzeigen. Klicken Sie, um ein Handlebars-Tag zuzuweisen und den richtigen Steckplatzstatus festzulegen.

   ![Mauszeiger-zu-Tag-Funktion mit Slot-Status für ein Logo-Feld](/help/assets/template-slot-state.png){width="500" zoomable="yes"}

   >[!TIP]
   >
   > **Steckplatzstatus**
   >
   > Weisen Sie jedem erkannten Feld den entsprechenden Slot-Status zu:
   >
   > | **Steckplatzstatus** | **Beschreibung** | **Verwenden Sie für** |
   > |---|---|---|
   > | **Sonstige (bearbeitbar)** | KI generiert zur Laufzeit Inhalte für dieses Feld oder ermöglicht die manuelle Bearbeitung eines benutzerdefinierten Felds. | Überschriften, Textkörper, CTAs - überall dort, wo KI-Variation gewünscht ist. Oder benutzerdefinierte Felder für die manuelle Bearbeitung oder den Austausch von Inhaltsfragmenten. |
   > | **Behoben** | Feld kann weder von KI noch von Benutzern geändert werden. | Rechtliche Hinweise, regulatorische Fußnoten, Abmelde-Links. |

1. Alternativ dazu können Sie die HTML manuell in der Registerkarte „Code“ bearbeiten und auf die Schaltfläche **[!UICONTROL Felder automatisch erkennen]** klicken, um die Erkennung erneut auszuführen und die Feldliste zu aktualisieren.

1. Klicken Sie auf **[!UICONTROL Weiter]**, wenn Sie mit der Vorlagenvorschau zufrieden sind.

1. Geben Sie in _[!UICONTROL Vorlagendetails ein und laden Sie]_ hoch, benennen Sie Ihre Vorlage und wählen Sie einen **[!UICONTROL Kanal]**-Typ aus.

   Vorlagenname und Kanaltyp sind erforderlich. Zusätzliche Anforderungen können Folgendes umfassen:

   - **Meta**: Erfordert ein Seitenverhältnis
   - **Banner- und Display-Anzeige**: Erfordert Dimensionen

1. Fügen Sie so viele Details wie möglich hinzu, um die Vorlagenidentifizierung bei Suchen und Filtern zu verbessern.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

### Vorlage aktualisieren

Vorlagen können statische Dateien wie Symbole oder Logos enthalten. [Statischer Inhalt](/help/user-guide/templates/customize-template.md#static-content) wird nach der Erstellung der Vorlagenvorschau nicht gespeichert. GenStudio for Performance Marketing verweist weiterhin auf den in der Vorlage bereitgestellten Quell-Link. Verwenden Sie „Aktualisieren“, um die Vorlagenvorschau mit den neuesten Versionen dieser Assets zu aktualisieren.

**Aktualisieren der Vorlage**:

1. Wählen Sie in _[!DNL Content]_&#x200B;den Abschnitt **[!UICONTROL Vorlagen]**&#x200B;aus.

2. Klicken Sie auf eine Vorlage, um eine vollständige Ansicht und eine Liste der Details anzuzeigen.

3. Klicken Sie oben rechts auf **[!UICONTROL Aktualisieren]** (kreisende Pfeile), um eine Aktualisierung aller in der Vorlage verwendeten Assets durchzuführen.

### Erstellen eines Erlebnisses mit einer Vorlage

Suchen und verwenden Sie eine vorhandene Vorlage in GenStudio for Performance Marketing, um weitere Erlebnisse zu erstellen.

**So erstellen Sie ein Erlebnis mit einer Vorlage**:

1. Wählen Sie in _[!DNL Content]_&#x200B;den Abschnitt **[!UICONTROL Vorlagen]**&#x200B;aus.

2. Klicken Sie auf eine Vorlage, um eine vollständige Ansicht und eine Liste der Details anzuzeigen.

3. Klicken Sie oben rechts auf Erlebnis erstellen **(Pinsel) , um die Vorlage zu verwenden.**

4. Fahren Sie mit dem [Erstellen](/help/user-guide/create/overview.md#create-use-cases) eines Erlebnisses fort.

## Vorlagen aus AJO und Marketo

Sie können eine Vorlage hochladen, die Sie in Adobe Journey Optimizer (AJO) oder Marketo erstellt haben. GenStudio for Performance Marketing erkennt anwendungsspezifische Muster und ignoriert sie, wobei das Originalformular für die weitere Verwendung in AJO oder Marketo beibehalten wird. Sie müssen keine Änderungen an der ursprünglichen AJO- oder Marketo-Syntax vornehmen.

Um AJO-Vorlagen aus Ihrer Journey Optimizer-Bibliothek in GenStudio zu verwenden (einschließlich der Registerkarte **[!UICONTROL AJO-Vorlage]** beim Erstellen von E-Mail-Erlebnissen), muss Ihr Unternehmen die App [Journey Optimizer für GenStudio](/help/extensibility/journey-optimizer-for-genstudio.md) von Adobe Exchange installieren und konfigurieren.

Um Marketo-Vorlagen aus Ihrer Marketo Engage-Bibliothek in GenStudio zu verwenden (einschließlich der Registerkarte **[!UICONTROL Marketo-Vorlagen]** beim Erstellen von E-Mail-Erlebnissen), muss Ihr Unternehmen [Marketo für GenStudio](/help/extensibility/marketo-for-genstudio.md) von Adobe Exchange installieren und konfigurieren.

Zu den erkannten Anwendungsmustern gehören:

- **AJO**: `{{profile.*}}`, `{{context.*}}`
- **Marketo**: `{{my.*}}`, `{{lead.*}}`, `{{system.*}}`

>[!BEGINSHADEBOX]

**Voraussetzungen**

- Die Anwendung (AJO, Marketo) und GenStudio for Performance Marketing müssen zur Integration derselben IMS-Organisation angehören
- Benutzer müssen die Rolle „Mitarbeiter“ (die niedrigste Ebene) oder höher haben

>[!ENDSHADEBOX]

Passen Sie als Nächstes [Ihre Vorlage](/help/user-guide/templates/customize-template.md) mit Platzhaltern an, um anzugeben, wo GenStudio for Performance Marketing Inhalte für Sie generieren soll. [Vorlage hinzufügen](#add-a-template) zum [!DNL Content]-Repository und Vorlage validieren. Nehmen Sie mit dem Code-Editor kleinere Korrekturen vor.
