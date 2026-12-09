---
title: Verbinden eines Paid Media-Kontos
description: Verbinden Sie ein Paid-Media-Konto, um Ihre Anzeigen und Medien mit Adobe GenStudio for Performance Marketing zu aktivieren und zu überwachen.
level: Intermediate
role: Admin, Developer
feature: Reporting and Insights, Delivery and Activation
exl-id: e699041e-b462-45b3-8c4c-4de0d52cf0e6
TQID: 'https://experienceleague.adobe.com/bRZULjpCSNLeF7gVMmP1Kzm2OiWhRZwQ-X-1Z-a7IpY'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: dd48f9df-f2e2-49fe-a918-332a8e240ffe
    internal-label: Channels
  - id: e61505eb-ae0c-4fa0-a6cc-9f95313d4431
    internal-label: Reporting and insights
  - id: ee346811-ac0a-4c8b-a4ad-0e52218e112c
    internal-label: Delivery and activation
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '333'
ht-degree: 0%
---
# Verbinden eines Paid-Media-Kontos

Ein _Paid-Media-Konto_ bezieht sich auf ein Konto auf einer Werbeplattform eines Drittanbieters, auf der Unternehmen Paid-Advertising-Kampagnen verwalten und ausführen. Diese Konten werden verwendet, um Produkte, Dienstleistungen oder Marken über gebührenpflichtige Kanäle wie Social-Media-Plattformen und Display-Netzwerke zu bewerben. Durch die Verbindung eines Paid-Media-Kontos mit GenStudio for Performance Marketing können Sie den Datenaustausch optimieren, [die Kampagnenleistung in Insights überwachen](/help/user-guide/insights/overview.md) und [mit Activate](/help/user-guide/activation/overview.md) neue Anzeigenplatzierungen bereitstellen.

Wenn die projektbasierte Zugriffssteuerung aktiviert ist, überprüfen Sie das [aktive Projekt](/help/user-guide/work-with-projects.md) und das beabsichtigte verbundene Konto. Verbundene Konten können einem oder mehreren Projekten zugewiesen oder [!DNL GenStudio for Performance Marketing] zur Verfügung gestellt werden. Diese Zuweisungen gelten sowohl für Insights als auch für Activate. Siehe [Verknüpftes Konto Projekten zuweisen](/help/user-guide/work-with-projects.md#assign-a-connected-account-to-projects). Wenn das erwartete verbundene Konto nicht verfügbar ist, bitten Sie Ihren Administrator, den Zugriff zu überprüfen.

## Datenaufnahme

Zunächst importiert GenStudio for Performance Marketing die historischen Daten der letzten sechs Monate. Dadurch erhalten Sie relevante Einblicke, um Trends zu analysieren, die Leistung zu bewerten und fundierte Entscheidungen zu treffen. Der vollständige Datenaufnahmevorgang kann je nach Datenvolumen in Ihrem Konto ein bis fünf Tage dauern.

>[!BEGINSHADEBOX]

**Datenerfassungs- und -aufbewahrungsrichtlinie**

GenStudio for Performance Marketing bewahrt Kanaldaten 13 Monate lang auf. Diese Aufbewahrungsrichtlinie umfasst die sechs Monate an Daten, die während der ersten Verbindung aufgenommen wurden, um eine umfassende historische Datenanalyse und Berichterstellung sicherzustellen.

>[!ENDSHADEBOX]


## Verbindung zu einem Paid Media-Konto herstellen

1. Klicken Sie auf die Auslassungszeichen **[!UICONTROL … Mehr]** in der linken unteren Navigation.

1. Select **[!UICONTROL Einstellungen]** mit dem Zahnradsymbol.

1. Wählen Sie in _[!UICONTROL Einstellungen]_ einen Connector-Typ aus dem Abschnitt _[!UICONTROL Data Connectors]_ aus und klicken Sie auf **[!UICONTROL Verbinden]**.

   Wenn bereits verbundene Konten vorhanden sind, können Sie optional auf _Verbundene Konten_ klicken, um eine Liste der Kontonamen, Details und Status anzuzeigen.

1. Select - der Connector-Typ. Lesen Sie die spezifische Anleitungsseite für den Connector-Typ, den Sie für Voraussetzungen ausgewählt haben, und um die Verbindungsschritte abzuschließen:

   - [Google Campaign Manager 360](google-cm360.md)
   - [LinkedIn](linkedin-ads.md)
   - [Meta-Anzeigen](meta-ads.md)
