---
title: E-Mail-Ereignisse
description: Erfahren Sie mehr über E-Mail-Erlebnisse in Adobe GenStudio for Performance Marketing, einschließlich des Arbeitsflächen-Verhaltens und des Austausches von Inhaltsfragmenten aus genehmigten Bibliotheken.
feature: Create Canvas, Media Templates
role: User
level: Beginner
exl-id: e2bddd02-914e-43a8-92b6-fdcbced94a6a
TQID: 'https://experienceleague.adobe.com/-lwSfvc0TnVd8byNT-5OfoEsXz7yaeIifcHOJtp-n4c'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a8b28c00-da6e-4d27-8667-80f790ad8972
    internal-label: Email experiences
  - id: be495d08-ecd1-455f-951e-c22de504e667
    internal-label: Content generation
  - id: dee4e9a9-78d1-4953-8179-f8da6117027d
    internal-label: Create canvas
  - id: ee4b6e5f-5b7a-421b-9859-0f964841a866
    internal-label: Meta experiences
  - id: e65b668e-f73f-400b-be97-cb6a0ed5e208
    internal-label: Media templates
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 4d35c796d2968255c3e1f525215cfe71434f8e23
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 1%
---
# E-Mail-Erfahrungen

Mit Adobe GenStudio for Performance Marketing können Sie die [Erstellung wirkungsvoller E-Mail-Erlebnisse](/help/user-guide/create/create-email-experience.md) mit generativer KI optimieren.

[!DNL Create] ermöglicht es modernen Marketing-Experten, [Richtlinien](/help/user-guide/guidelines/overview.md), Bild-Assets und eine [gut gestaltete Eingabeaufforderung](/help/user-guide/effective-prompts.md) zu verwenden, um schnell [markenorientierte E-Mail-Erlebnisse zu erstellen](/help/user-guide/create/create-email-experience.md).

Beim Generieren von E-Mail-Erlebnissen werden vier Varianten erstellt und auf der Arbeitsfläche angezeigt.

Zu den bearbeitbaren Abschnitten eines E-Mail-Erlebnisses gehören:

* Pre-header
* Überschrift
* Unterüberschrift
* Textkörper
* Call to action (CTA)
* Bild

Siehe [Vorlagenelemente](/help/user-guide/templates/use-templates.md#template-elements).

<!-- 
## Email capabilities

Content creators and marketers can produce brand-consistent email experiences in GenStudio for Performance Marketing. 
-->

## E-Mails mit mehreren Abschnitten

E-Mail-Erlebnisse können mehrere Abschnitte enthalten, sodass sie vollständig an Ihre Marke und Ihre Ziele angepasst werden können. [Select [!DNL Products] und visuelle Assets für jeden Abschnitt](/help/user-guide/create/create-email-experience.md#add-parameters) und verwenden [strukturierte Eingabeaufforderungen](/help/user-guide/effective-prompts.md#structured-prompts), um eindeutige Inhalte zu erstellen. Jeder Abschnitt unterstützt ein visuelles Asset.

Unter [Anpassen von Vorlagen mit Abschnitten](/help/user-guide/templates/customize-template.md#sections-or-groups) erfahren Sie, wie Sie eine Vorlage mit mehreren Abschnitten erstellen.

## Progressives Laden

Wenn der Inhaltserstellungsprozess beginnt, wird jeder Abschnitt des generierten Inhalts in E-Mail-Varianten schrittweise auf der Arbeitsfläche geladen. Erlebnisse, Assets sowie Felder und Abschnitte in Erlebnissen werden bei ihrer Erstellung einzeln auf der Arbeitsfläche angezeigt.

Wenn Sie auf **[!UICONTROL Generieren]** klicken, wird unten auf der Arbeitsfläche eine Ladeanzeige angezeigt, die Sie über den Fortschritt der Generierung informiert.

Jedes Feld und jeder Abschnitt von E-Mail-Erlebnissen wird schrittweise in dieser Reihenfolge geladen:

1. Variantennamen
1. Betreffzeilen für alle Varianten
1. Pre-Header
1. Überschriften, E-Mail-Textkörper (für E-Mails mit nur einem Abschnitt) und Aktionsaufrufe
1. Textkörper der E-Mail für nachfolgende Abschnitte (für E-Mails mit mehreren Abschnitten)
1. Markenvalidierung

   Die Markenvalidierung und die Inhaltsüberprüfung werden durchgeführt, und für jede Variante wird die Zusammenfassung der [_Inhaltsüberprüfung_](/help/user-guide/guidelines/brand-validation.md#content-check-summary) ausgefüllt.

## Zeichenanzahl

Nachdem Sie einen Satz von E-Mail-Varianten erstellt haben, können Sie die für jeden Abschnitt angezeigte Zeichenzahl sehen. Bewegen Sie den Mauszeiger über einen generierten Abschnitt, z. B. die Betreffzeile oder den Hauptteil, oder klicken Sie darauf, und sehen Sie sich den Abschnittsnamen und die Zeichenanzahl für diesen Abschnitt an.

![Zeichenanzahl](/help/assets/character-count.png){width="500" zoomable="yes"}

## Austausch von Inhaltsfragmenten {#content-fragment-swap}

>[!NOTE]
>
>Der Austausch von Inhaltsfragmenten ist heute für **E-Mail**-Erlebnisse auf der Arbeitsfläche verfügbar. Der **Channel-Support für Horizont** wird in Kürze verfügbar sein.

E-Mail-Inhalte von Unternehmen benötigen häufig sowohl neu generierte Kopien als auch genehmigte Modulbausteine (z. B. Haftungsausschlüsse, Sicherheitssprache, Angebote und regulierte Ansprüche) sowie Inhalte, die Sie für Vorlagen gestalten. Teams, die modulare Inhalte in [!DNL Adobe Experience Manager] speichern, können diese Inhalte suchen und austauschen, um sie in E-Mail-Erlebnissen zu verwenden, ohne [!DNL GenStudio for Performance Marketing] verlassen zu müssen. Dies kann für Folgendes nützlich sein:

* **Compliance-bewusster Inhalt:** KI kann kreative Slots füllen, während Compliance-genehmigte Fragmente injizierbare Slots ersetzen. Gesperrte rechtliche Bereiche bleiben durch den Export unverändert.
* **Wiederverwendbare genehmigte Inhaltskomponenten:** Genehmigte Überschriften, regionale Haftungsausschlüsse oder Produktbeschreibungen können das Aufzeichnungssystem in [!DNL Adobe Experience Manager] bleiben, während Autoren sie ohne Umgehungslösungen durch Kopieren und Einfügen in Varianten abrufen.

Ersteller stellen Erlebnisse auf der Arbeitsfläche zusammen; Marken- und Compliance-Teams führen Genehmigungs-Workflows in [!DNL Adobe Experience Manager] durch; IT- und Integrations-Teams verbinden Repositorys und Berechtigungen, die Ihre Organisation benötigt.

![Austausch von Inhaltsfragmenten](./cf-swap.png){width="500" zoomable="yes"}

Wenn Ihr Unternehmen den Austausch von Inhaltsfragmenten aktiviert, können Sie Folgendes erwarten:

* Inhaltsfragmentfelder können aus einer verbundenen Inhaltsbibliothek gefüllt werden, anstatt nur manuell eingegeben oder die KI-Generierung durchgeführt zu werden.
* Durchsuchen, Suchen und Filtern von Fragmenten mithilfe von Metadaten wie Kampagne, Persona, Kanal, Sprache und Marke.
* Eine Repository-Auswahl ist verfügbar, wenn mehrere Repositorys konfiguriert sind.
* Vorschau eines Fragments, bevor es Feldtext ersetzt.
* Übertragen einer Fragmentauswahl auf alle Varianten in einer Aktion.

![Benutzeroberflächenbereich für Inhaltsfragmente](./cf-pane.png){width="500" zoomable="yes"}

Ihr Unternehmen wählt aus, welche Inhaltsfragmentquellen und Repositorys verfügbar sind. Unter [Inhaltsfragmenterweiterung suchen](/help/extensibility/deploy-app.md#find-content-fragment-extension) finden Sie, wie Admins Quellen konfigurieren und wie Autoren die Kopie auf der Arbeitsfläche mit **[!UICONTROL Austausch]** austauschen.

Sie können ein genehmigtes E-Mail-Erlebnis auf der HTML-Arbeitsfläche auch in mehrere Sprachen übersetzen. Siehe [Übersetzen und Lokalisieren von Erlebnissen](/help/user-guide/create/translate-experiences.md).
