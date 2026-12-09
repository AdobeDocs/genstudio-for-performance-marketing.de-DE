---
title: Bereitstellen von Adobe GenStudio for Performance Marketing
description: Erfahren Sie mehr über die Bereitstellung des GenStudio for Performance Marketing-Produkts.
level: Beginner
feature: Generative AI
role: Admin
exl-id: 7a9f8de1-79e7-455c-ae0f-e7646febc483
TQID: https://experienceleague.adobe.com/cAOdJx0J4GtlITBp0dd-gJqDwM55ynoZNfN2eYWd5SI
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '595'
ht-degree: 1%
---
# Bereitstellen von Adobe GenStudio for Performance Marketing

Ein Adobe-Systemadministrator führt die anfänglichen Bereitstellungsaufgaben in der [Adobe Admin Console](https://helpx.adobe.com/de/enterprise/using/admin-console.html#Overview) aus. Über die Admin Console kann ein Adobe-Systemadministrator auf das GenStudio-Produktprofil zugreifen und Benutzenden verfügbare Produktlizenzen zuweisen.

>[!NOTE]
>
>Nur Adobe-Systemadministratoren können Aktivierungsaufgaben implementieren, für die der Zugriff auf Adobe Admin Console erforderlich ist.

>[!IMPORTANT]
>
>Fügen Sie keine neuen Produktprofile hinzu und bearbeiten oder löschen Sie sie nicht. Eine Änderung der Standardproduktprofile kann Ihre GenStudio for Performance Marketing-Bereitstellung ernsthaft stören.

## Schritt 1: Zugriff auf das Produktprofil in Adobe Admin Console

Innerhalb der Admin Console definiert das Produktprofil Regeln und Benutzerprofile, die für die Erstellung und Verwaltung von Marken und Kampagnen in GenStudio for Performance Marketing eindeutig sind.

**Zugriff auf das GenStudio-Produktprofil**

1. Klicken Sie in Ihrer Begrüßungs-E-Mail auf **Erste Schritte**, um zur [Adobe Admin Console](https://helpx.adobe.com/de/enterprise/using/admin-console.html#Overview) zu navigieren.

1. Melden Sie sich mit Ihrer Adobe ID bei der Admin Console an.

   Nach erfolgreicher Anmeldung sehen Sie die Registerkarte _Übersicht_ der Adobe Admin Console.

1. Navigieren Sie zur Registerkarte _Produkte_. Auf dieser Registerkarte werden alle Adobe-Produkte angezeigt, die Ihr Unternehmen erworben hat.

1. Select **[!UICONTROL GenStudio]** aus der Liste der Produkte. Die Konsole zeigt das GenStudio-Produktprofil an, das wichtige Informationen zu den von Ihrem Unternehmen erworbenen Produktlizenzen anzeigt. Darüber hinaus bietet es Optionen zum Verwalten dieser Lizenzen.

Sie können jetzt -Benutzenden Lizenzen zu GenStudio for Performance Marketing zuweisen (bereitstellen). Wenn Sie sich bei der falschen Organisation angemeldet haben, wechseln Sie zur richtigen Organisation, bevor Sie versuchen, Benutzern Berechtigungen zuzuweisen. Um Ihre Organisation zu ändern, klicken Sie oben rechts auf den Organisationsnamen und wählen Sie die Organisation **GenStudio** aus.

## Schritt 2: Bereitstellen von Benutzern

Bei der Benutzerbereitstellung in der Admin Console werden Benutzenden Produktlizenzen zugewiesen. Diese Benutzer müssen zur IMS-Organisation gehören, die im Produktprofil angegeben ist. Sie können Benutzende für Ihre GenStudio for Performance Marketing-Organisation auf die gleiche Weise bereitstellen wie Benutzende für andere Adobe-Produkte. Sie können Benutzer manuell hinzufügen oder Benutzer stapelweise importieren.

>[!TIP]
>
>Weisen Sie sich selbst Berechtigungen für GenStudio System Manager zu, um Systemverwaltungsaufgaben in GenStudio for Performance Marketing durchzuführen.

**Voraussetzungen**:

Vorbereiten der Bereitstellung durch Ermitteln grundlegender Informationen:

* Vor- und Nachname
* Firmen-E-Mail-Adresse
* Typ der Berechtigungen zum Zuweisen von Benutzern

Anleitungen zum Zuweisen von GenStudio for Performance Marketing-Benutzerrollen finden Sie unter [Benutzerrollen und -berechtigungen](user-roles.md).

Sie können Benutzer einzeln hinzufügen oder Kontoinformationen für mehrere Benutzer importieren:

* [Benutzer einzeln verwalten](https://helpx.adobe.com/de/enterprise/using/manage-users-individually.html#add-users)

* [Mehrere Benutzer verwalten/CSV-Massen-Upload](https://helpx.adobe.com/de/enterprise/using/bulk-upload-users.html)

Nachdem Sie Benutzer zur GenStudio for Performance Marketing Ihres Unternehmens hinzugefügt haben, kann ein GenStudio-Systemmanager [die Marken- und Medienrichtlinien Ihres Unternehmens einrichten](get-started.md).

## Projektbasierte Zugriffssteuerung

Für Unternehmen, die auf eine projektbasierte Zugriffssteuerung umstellen, koordinieren Sie die Projekteinrichtung und die Zugriffsprüfungen mit Ihrem Adobe-Account-Team. Die Produktbereitstellung ist nur ein Teil der Vorbereitung Ihres Unternehmens auf projektbasierte Arbeit.

Siehe [Migration zur projektbasierten Zugriffssteuerung](migrate-project-access-control.md) zur Vorbereitung durch den Administrator und [Arbeiten mit Projekten](work-with-projects.md) zur täglichen Projektauswahl. Verwenden Sie weiterhin die oben beschriebenen Standardproduktprofile.

Verwenden Sie beim Überprüfen einer Benutzergruppe in der Admin Console **[!UICONTROL Zugewiesene Produktprofile]**, um ihre Profilzuweisung zu überprüfen. Dieses Beispiel zeigt ein Collaborators -Produktprofil, das der Gruppe „Projekt A - Mitarbeiter“ zugewiesen ist. Ein Gruppenname ist kein Ersatz für die Überprüfung seiner tatsächlichen Zuweisungen.

![Registerkarte „Zugewiesene Produktprofile“ für Projekt A-Mitwirkende, auf der das Adobe GenStudio-Mitwirkungsprofil angezeigt wird](/help/assets/project-access-group-product-profile.png){width="700" zoomable="yes"}
