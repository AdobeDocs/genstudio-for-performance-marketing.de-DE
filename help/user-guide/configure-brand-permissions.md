---
title: Konfigurieren von Markenberechtigungen
description: Erfahren Sie, wie Sie den Zugriff auf den Projekt-Editor und das System Manager-Produktprofil konfigurieren, damit Benutzer Marken in ihren vorgesehenen Projekten erstellen, bearbeiten und veröffentlichen können.
level: Intermediate
feature: Brand Personalization, Generative AI
exl-id: fc33ecd3-4403-4045-87af-012a0377226c
TQID: 'https://experienceleague.adobe.com/13RaDoLWSm8KjpzgsMkxAUOULez15KTUj6xF3QSb3vE'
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
subfeature_v2:
  - id: fee2c7a9-112e-463c-b451-44aaecaa6966
    internal-label: Brand personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a0d4a8acdaa8d6af9530ef03e8121a92627ef831
workflow-type: tm+mt
source-wordcount: '776'
ht-degree: 3%
---
# [!DNL Brand] Berechtigungen zuweisen

Mit der projektbasierten Zugriffssteuerung in [!DNL GenStudio for Performance Marketing] kann ein Projekt eine oder mehrere Marken enthalten. Benutzer, die beide unten stehenden Anforderungen erfüllen, können Marken in jedem Projekt erstellen, zu dem sie als Redakteure eingeladen werden. Ein separates Projekt mit dem Namen `Adobe GenStudio Brands` ist nicht erforderlich.

Um Marken in einem Projekt zu erstellen, zu bearbeiten und zu veröffentlichen, benötigt ein Benutzer beides:

* Eine Einladung zum Projekt mit der Projektberechtigung **[!UICONTROL Editor]**.
* Mitgliedschaft in einer Benutzergruppe, der das Produktprofil **[!UICONTROL Adobe GenStudio System Manager]** zugewiesen ist.

Das Produktprofil und die Projektberechtigung dienen verschiedenen Zwecken. Die Zuweisung des System Manager-Produktprofils ersetzt nicht das Einladen des Benutzers oder seiner Gruppe als Editor in das beabsichtigte Projekt.

>[!NOTE]
>
>Diese Anleitung gilt für Organisationen mit aktivierter projektbasierter Zugriffssteuerung. Wenn Ihr Unternehmen den Wechsel nicht vollzogen hat, bestätigen Sie die entsprechende Einrichtung mit Ihrem Adobe-Account-Team.

Ein Adobe-Systemadministrator verwaltet Benutzergruppen und Produktprofile in der [Adobe Admin Console](https://helpx.adobe.com/de/enterprise/using/admin-console.html#Overview). Gehen Sie wie folgt vor, um eine Gruppe vorzubereiten und ihren Mitgliedern Zugriff auf das Projekt zu gewähren, in dem sie Marken verwalten.

## Schritt 1: Erstellen einer Benutzergruppe

Verwenden Sie eine bestehende Benutzergruppe für Ihre Brand Manager oder erstellen Sie eine für Personen, die dasselbe Produktprofil und denselben Projektzugriff benötigen.

**Erstellen einer Benutzergruppe**:

1. Melden Sie sich bei Admin Console an und navigieren Sie zu **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzergruppen]**.

1. Klicken Sie auf **[!UICONTROL Neue Benutzergruppe]**. Das Popup-Fenster _Neue Benutzergruppe erstellen_ wird geöffnet.

1. Fügen Sie dem Feld **[!UICONTROL Name der Benutzergruppe]** einen informativen Namen der Benutzergruppe hinzu, um den Zweck der neuen Gruppe zu identifizieren. Beispiel: `Brand managers`.

1. Fügen Sie optional eine Beschreibung der Gruppe und ihres Zwecks hinzu.

1. Klicken Sie auf **[!UICONTROL Speichern]**. Admin Console öffnet das Popup _Neue Gruppe_ mit dem Namen der neu erstellten Gruppe.

Siehe [Benutzergruppen verwalten](https://helpx.adobe.com/de/enterprise/using/user-groups.html) im _Administrationshandbuch für Unternehmen und Teams_.

## Schritt 2: Zuweisen des Produktprofils zur Benutzergruppe {#step-2-assign-a-genstudio-system-manager-profile-to-the-user-group}

Weisen Sie der Benutzergruppe das Produktprofil **[!UICONTROL Adobe GenStudio System Manager]** zu. Mitglieder benötigen außerdem Editor-Zugriff auf das beabsichtigte Projekt, bevor sie dort Marken erstellen, bearbeiten und veröffentlichen können.

**So weisen Sie der Benutzergruppe ein Profil zu**:

1. Navigieren Sie zur Benutzergruppe und wählen Sie die Registerkarte **[!UICONTROL Zugewiesene Produktprofile]** aus.

1. Select **[!UICONTROL Profil zuweisen]**. Das Popup-Fenster **[!UICONTROL Produkte und Profile zuweisen]** wird geöffnet.

1. Select **[!UICONTROL Adobe GenStudio]** aus der Liste **[!UICONTROL Select-Produkte]**.

1. Wählen Sie **[!UICONTROL Anwenden]** aus. Das Popup-Fenster **[!UICONTROL Select-Produktprofile]** wird geöffnet.

1. Select **[!UICONTROL Adobe GenStudio System Manager]**.

1. Wählen Sie **[!UICONTROL Anwenden]** aus. Das Popup **[!UICONTROL Produkte und Profile zuweisen]** zeigt das ausgewählte Produktprofil an.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

Siehe [Zuweisen von Produktprofilen zu Benutzergruppen](https://helpx.adobe.com/de/enterprise/using/user-groups.html) im _Handbuch zur Unternehmens- und Team-Administration_.

## Schritt 3: Benutzer zur Benutzergruppe hinzufügen

Fügen Sie die Benutzer, die Marken verwalten sollen, mit dem System Manager-Produktprofil zur Gruppe hinzu. Die Gruppenmitgliedschaft stellt das Produktprofil bereit. Der Projektzugriff wird separat konfiguriert.

**So fügen Sie Benutzer zur Benutzergruppe hinzu**:

1. Navigieren Sie in der _Admin Console_ zu **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzergruppen]**.

1. Select : Der Name der Benutzergruppe. Das Popup-Fenster _Benutzer zu dieser Benutzergruppe hinzufügen_ wird geöffnet.

1. Fügen Sie einen neuen oder vorhandenen Benutzer anhand des Benutzernamens oder der E-Mail-Adresse hinzu. Wenn Sie einen Namen oder eine E-Mail-Adresse für einen bestehenden Benutzer eingeben, wird dieses Feld automatisch mit übereinstimmenden Namen für bekannte Benutzer ausgefüllt, die zu dieser Adobe-Organisation gehören. Erfahren Sie mehr über das Verwalten von Benutzergruppen in [Benutzergruppen verwalten](https://helpx.adobe.com/de/enterprise/using/user-groups.html) im _Administrationshandbuch für Unternehmen und Teams_.

Das Hinzufügen von Benutzern zur Gruppe ersetzt nicht die Projekteinladung in Schritt 5.

## Schritt 4: Wählen Sie das Projekt {#step-4-create-a-brands-project}

Wählen Sie das Projekt aus, das die Marken enthalten soll. Verwenden Sie ein vorhandenes Projekt oder erstellen Sie bei Bedarf ein Projekt für die Arbeit Ihres Teams. Es ist kein bestimmter Projektname erforderlich.

Siehe [Projekte verwalten](https://helpx.adobe.com/de/enterprise/using/projects-in-business-storage.html) im _Administrationshandbuch für Unternehmen und Teams_.

## Schritt 5: Benutzergruppe zum Projekt einladen

Laden Sie die Gruppe mit dem System Manager-Produktprofil in das Projekt ein, in dem ihre Mitglieder Marken erstellen, bearbeiten und veröffentlichen. Sie können auch einzelne Gruppenmitglieder als Bearbeiter zum Projekt einladen.

**Die Benutzergruppe zum Projekt einladen**:

1. Öffnen Sie das Dialogfeld **[!UICONTROL Personen einladen]** des beabsichtigten Projekts.

1. Fügen Sie die Benutzergruppe mit dem System Manager-Produktprofil hinzu.

1. Select **[!UICONTROL Editor]** als Projektberechtigung.

1. Select **[!UICONTROL Als Editor einladen]**.

Vergewissern Sie sich, dass die vorgesehenen Benutzer zur Gruppe gehören und Editor-Zugriff auf das richtige Projekt haben. Sie können dieses Projekt dann in [!DNL GenStudio for Performance Marketing] auswählen, um Marken zu erstellen, zu bearbeiten und zu veröffentlichen.

Siehe [Arbeiten mit Projekten](work-with-projects.md) für die Projektauswahl, [Marken](guidelines/brands.md) für die Markenanleitung und [Benutzerrollen und -berechtigungen](user-roles.md#project-access) für die Unterscheidung zwischen Produktrollen und Projektzugriff.
