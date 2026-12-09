---
title: Asset-Details
description: Adobe GenStudio for Performance Marketing speichert genehmigte Inhalte mit Rich-Metadaten, um die Suche und die Leistung zu verfolgen.
feature: Generative AI, Content Attributes, Content Management
exl-id: 2be5cfee-f315-4ad6-8cf0-a8d3929b9ba3
TQID: 'https://experienceleague.adobe.com/Hm7qcrP6VcXf6IqZ2pYybduNyjjV8kdWj571gcRpglI'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f321b88b-6bb7-49cc-a16a-ae2b665ebd32
    internal-label: Content attributes
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a8b28c00-da6e-4d27-8667-80f790ad8972
    internal-label: Email experiences
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: b03d2162-d906-40a0-9cbd-001391e22d4a
    internal-label: Content performance
  - id: dd48f9df-f2e2-49fe-a918-332a8e240ffe
    internal-label: Channels
  - id: e3878dde-4b87-4290-9e81-ed7ee6eb83fe
    internal-label: Experiences
  - id: ec92a2bc-afe3-4ff0-a985-0c8ef22b4da0
    internal-label: Content management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '767'
ht-degree: 1%
---
# Asset-Details

Adobe GenStudio for Performance Marketing speichert genehmigte Inhalte mit Rich-Metadaten für die Auffindbarkeit und das Performance-Tracking.

Jedem Asset (einschließlich Erlebnissen und Vorlagen) sind _Details_ (Metadaten) zugeordnet, die Ihnen bei der Identifizierung, Verfolgung, Verwendung und Nutzung der Content-Performance helfen.

Wenn die projektbasierte Zugriffssteuerung aktiviert ist, überprüfen Sie das [aktive Projekt](/help/user-guide/work-with-projects.md) und Ihren Zugriff auf das Element, bevor Sie seine bearbeitbaren Metadaten ändern. Fehlende Inhalte können auf einen Projektkontext oder ein Zugriffsproblem hinweisen, nicht auf fehlende Metadaten.

**Asset-Details anzeigen**:

1. Wählen Sie in _[!DNL Content]_ein Asset, ein Erlebnis oder eine Vorlage aus. Durch Klicken auf ein Asset wird eine zielgerichtete Ansicht des Assets geöffnet.

1. Überprüfen Sie in der Asset-Ansicht den Abschnitt _[!UICONTROL Details]_ auf der rechten Seite.

1. Wenn der Abschnitt _[!UICONTROL Details]_ nicht sichtbar ist, klicken Sie auf das Symbol **[!UICONTROL Informationen]** (i).

Asset-Details enthalten Metadaten, die während des Erstellungs- oder Upload-Prozesses angewendet wurden. Asset-Metadatentypen enthalten [Systemmetadaten](#system-metadata) und [benutzerdefinierte Metadaten](#user-defined-metadata).

Das folgende Bild-Asset enthält Systemmetadaten, die den Dateityp, die Größe und andere Eigenschaften beschreiben, ein benutzerdefiniertes Keyword und mehrere von KI erkannte Attribute und Farben.

![Details eines Assets mit mehreren Tags](/help/assets/content-asset-details.png)

>[!NOTE]
>
>Assets aus AEM-Repositorys zeigt verschiedene Metadaten an. Unter [Asset-Sichtbarkeit konfigurieren](connect-aem-repo.md#step-4-configure-asset-visibility) erfahren Sie, wie Sie [!DNL AEM Assets Content Hub] Asset-Details konfigurieren.

## Systemmetadaten

Einige Asset-Metadaten werden beim Hochladen eines Assets automatisch erfasst, z. B. Dateityp, Größe, Abmessungen, Quelle usw. Mit Ausnahme des Dateinamens können Sie keine standardmäßigen Systemmetadaten bearbeiten.

### Erzeugte Tags

Wenn Sie ein genehmigtes Asset in [!DNL Content] speichern, verwendet GenStudio for Performance Marketing die KI- und maschinellen Lernfunktionen von Adobe, um das Asset zu untersuchen und Tags basierend auf den Asset-Funktionen anzuwenden. Beispielsweise kann ein Bild einer Katze zu Attribut-Tags wie `pet photography` oder `cat` und Farb-Tags führen, die dominante Farben im Bild identifizieren. Sie können Tags, die erkannt und automatisch angewendet werden, nicht bearbeiten.

Unter [!DNL Insights] [Attributkategorien](/help/user-guide/insights/attributes.md#categories) finden Sie eine detaillierte Liste der Bild-, Video- und Textfunktionen.

### Erzeugte Inhaltsmetadaten

Die Informationen, die zum Generieren eines neuen Assets oder Erlebnisses verwendet werden, werden zu Metadaten, wie z. B. die Eingabeaufforderung, die verwendet wurde. Sie können die Eingabeaufforderung nach der Genehmigung des Inhalts nicht mehr bearbeiten, sondern sie als Ausgangspunkt für die Erstellung neuer Inhalte verwenden.

## Benutzerdefinierte Metadaten

Benutzerdefinierte Metadaten fügen dem Inhalt des Assets Marketing-Kontext hinzu, sodass Marketing-Fachleute verstehen können, wie das Asset verwendet und mit ihm interagiert wird.

Beim [Hochladen eines Assets](/help/user-guide/content/manage-assets.md#add-assets) können Sie eine Reihe optionaler Asset-Details definieren, die in GenStudio for Performance Marketing als Metadaten vorhanden sind. Das Einschließen weiterer Details kann die Asset-Identifizierung bei Suchen und Filtern verbessern.

**So bearbeiten Sie die benutzerdefinierten Metadaten**:

1. Wählen Sie in _[!DNL Content]_ein Asset, ein Erlebnis oder eine Vorlage aus. Durch Klicken auf ein Asset wird eine zielgerichtete Ansicht des Assets geöffnet.

1. Überprüfen Sie in der Asset-Ansicht den Abschnitt _[!UICONTROL Details]_ auf der rechten Seite.

1. Klicken Sie auf **[!UICONTROL Details bearbeiten]** (Bleistift), um Asset-, Erlebnis- oder Vorlagenmetadaten zu bearbeiten.

   Je mehr Details Sie angeben, desto zuverlässiger werden die Funktionen von GenStudio for Performance Marketing. Select kann ein oder mehrere Details aus der Liste hinzufügen oder ggf. ein neues eingeben, z. B. mit Schlüsselwörtern. Jedes hinzugefügte Detail wird unter der Liste angezeigt. Klicken Sie auf **`x`**, um ein Detail zu entfernen.

### Metadatendetails

In der folgenden Tabelle sind die Metadaten (Asset-Details) aufgeführt, die Sie beim Erstellen eines Assets definieren können.

| Feld | Beschreibung |
| -------------- | ----------- |
| Titel | Name des Assets; der Standardtitel kann der ursprüngliche Dateiname sein |
| [!DNL Campaigns] | [[!DNL Campaigns]](/help/user-guide/campaigns/overview.md) Werbeinhalte mit konsistentem Messaging zum Erreichen eines Geschäftsziels<br>Durch Klicken auf einen Kampagnen-Link gelangen Sie zur Übersichtsseite der Kampagne |
| [!DNL Brands] | [[!DNL Brands]](/help/user-guide/guidelines/brands.md) wurde zu GenStudio for Performance Marketing hinzugefügt und zur Verwendung veröffentlicht |
| [!DNL Products] | [[!DNL Products]](/help/user-guide/guidelines/products.md) zur Verwendung zu GenStudio for Performance Marketing hinzugefügt |
| [!DNL Personas] | [[!DNL Personas]](/help/user-guide/guidelines/personas.md) zur Verwendung zu GenStudio for Performance Marketing hinzugefügt |
| Kanäle | Plattformen für die Verteilung bestimmter Inhaltstypen wie E-Mail und Banner und Display-Anzeige |
| [!UICONTROL Zeitrahmen] | Zeitrahmen, für den das Asset verwendet wird, z. B. Quartal, Saison, Jahr usw. Beispiel: `Winter 2023` |
| Region | Regionen, für die das Asset verwendet wird. Beispiele: `North America`, `APAC`, `Italy` |
| Sprache | Sprachen, für die das Asset verwendet wird. Beispiel: `Spanish` |
| Suchbegriffe | Benutzerdefinierte Keywords werden zur weiteren Identifizierung von Asset-Merkmalen und -Zweck verwendet |

>[!TIP]
>
>Klicken Sie auf **[!UICONTROL Details bearbeiten]** (Bleistift), um Asset-Metadaten zu bearbeiten. Sie können beispielsweise den Asset-Namen ändern oder Schlüsselwörter hinzufügen oder entfernen.

## Erzeugungskontext

Der Abschnitt [!UICONTROL Erzeugungskontext] zeigt, welche Informationen zum Generieren des Erlebnisses verwendet wurden, z. B. die während des [!DNL Create]-Prozesses verwendeten `Prompt`. Diese insight kann Ihnen dabei helfen, noch erfolgreichere Varianten zu erstellen.

Die Informationen können Folgendes umfassen:

- Die Parameter `Brand`, `Product` und `Persona` wurden während des Prozesses [!DNL Create] ausgewählt
- `Subject line` und `Preheader` für E-Mail-Erlebnisse
- `Headline` und `Body` für Meta-Anzeigen

## Verlauf

Erweitern Sie den Abschnitt _[!UICONTROL Verlauf]_ in einem Erlebnis, um eine Zeitleiste mit Genehmigungen und Aktivitäten anzuzeigen. Beispiel: Ein genehmigtes Erlebnis zeigt das Genehmigungsdatum, die Genehmigungszeit und die genehmigende Person an:

```
Approved

December 10, 2024 at 6:00 PM by Username
```
