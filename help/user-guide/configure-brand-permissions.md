---
title: Konfigurieren von Markenberechtigungen
description: Erfahren Sie mehr über das Zuweisen von Berechtigungen für Ersteller und Bearbeiter von GenStudio for Performance Marketing [!DNL Brand].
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
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 4%
---
# [!DNL Brand] Berechtigungen zuweisen

>[!IMPORTANT]
>
>Dieses Verfahren und das zugehörige Video sind für Organisationen mit projektbasierter Zugriffssteuerung veraltet. Die folgenden separaten Setup-Schritte für Markenberechtigungen sind für dieses Modell nicht mehr erforderlich.

Mit der projektbasierten Zugriffssteuerung in [!DNL GenStudio for Performance Marketing] können System-Manager Markenrichtlinien in jedem Projekt erstellen und veröffentlichen, auf das sie zugreifen können. Benutzer können veröffentlichte Marken in allen Projekten sehen, zu denen sie eingeladen sind.

Verwenden Sie [Benutzerrollen und -berechtigungen](user-roles.md#project-access), [Arbeiten mit Projekten](work-with-projects.md) und [Marken](guidelines/brands.md), um aktuelle projektbasierte Anleitungen zu erhalten. Informationen zur Umstellung einer bestehenden Organisation finden Sie unter [Migration zur projektbasierten Zugriffssteuerung](migrate-project-access-control.md).

In den restlichen Schritten wird die Einrichtung der veralteten Version vor der projektbasierten Zugriffssteuerung beschrieben. Verwenden Sie sie nicht für eine aktivierte Organisation. Wenn Ihr Unternehmen den Wechsel nicht vollzogen hat, bestätigen Sie die entsprechende Einrichtung mit Ihrem Adobe-Account-Team.

Das Hinzufügen von Benutzenden und Benutzergruppen sind grundlegende Aufgaben, die alle Adobe-Produkte mit Berechtigungen gemeinsam haben und über die Admin Console verwaltet werden. Eine Übersicht über die Benutzerverwaltung und die Verfahren zum Hinzufügen von Benutzern und Benutzergruppen finden Sie unter [Adobe Admin Console-Benutzer](https://helpx.adobe.com/de/enterprise/using/users.html) im _Administrationshandbuch für Unternehmen und Teams_.

Das veraltete Video ist hier nicht mehr eingebettet. Verwenden Sie stattdessen die verknüpfte projektbasierte Anleitung .

## Schritt 1: Erstellen einer Benutzergruppe

**Erstellen einer Benutzergruppe**:

1. Melden Sie sich bei Admin Console an und navigieren Sie zu **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzergruppen]**.

1. Klicken Sie auf **[!UICONTROL Neue Benutzergruppe]**. Das Popup-Fenster _Neue Benutzergruppe erstellen_ wird geöffnet.

1. Fügen Sie dem Feld **[!UICONTROL Name der Benutzergruppe]** einen informativen Namen der Benutzergruppe hinzu, um den Zweck der neuen Gruppe zu identifizieren. Beispiel: „Brand Manager“.

1. Fügen Sie optional eine Beschreibung der Gruppe und ihres Zwecks hinzu.

1. Klicken Sie auf **[!UICONTROL Speichern]**. Admin Console öffnet das Popup _Neue Gruppe_ mit dem Namen der neu erstellten Gruppe.

Siehe [Benutzergruppen verwalten](https://helpx.adobe.com/de/enterprise/using/user-groups.html) im _Administrationshandbuch für Unternehmen und Teams_.

## Schritt 2: Zuweisen eines GenStudio System Manager-Profils zur Benutzergruppe

Nachdem Sie eine neue Benutzergruppe erstellt und Benutzer hinzugefügt haben, können Sie dieser Gruppe das Profil **Adobe GenStudio System Manager** zuweisen. Die mit dem zugewiesenen Profil verknüpfte Berechtigung gibt allen Benutzenden in dieser Gruppe GenStudio [!DNL Brands] Berechtigungen (Marken erstellen, aktualisieren und löschen).

**So weisen Sie der Benutzergruppe ein Profil zu**:

1. Navigieren Sie zur neu erstellten Benutzergruppe und klicken Sie auf die Registerkarte _Zugewiesene Produktprofile_.

1. Klicken Sie auf der Registerkarte _Zugewiesene Produktprofile_ auf **[!UICONTROL Profil zuweisen]**. Das Popup-Fenster _Produkte und Profile zuweisen_ wird geöffnet.

1. Select `Adobe GenStudio` aus der Liste _Select-Produkte_.

1. Klicken Sie auf **[!UICONTROL Übernehmen]**. Das Popup _Select-Produktprofile_ wird geöffnet und zeigt die mit Adobe GenStudio verknüpften Produktprofile an.

1. Wählen Sie `Adobe GenStudio system manager` aus.

1. Klicken Sie auf **[!UICONTROL Übernehmen]**. Das Popup _Produkte und Profile zuweisen_ wird geöffnet und zeigt das Produktprofil für die neu erstellte Benutzergruppe an.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

Siehe [Zuweisen von Produktprofilen zu Benutzergruppen](https://helpx.adobe.com/de/enterprise/using/user-groups.html) im _Handbuch zur Unternehmens- und Team-Administration_.

## Schritt 3: Benutzer zur Benutzergruppe hinzufügen

Um Benutzern die Berechtigung zum Erstellen, Bearbeiten und Veröffentlichen von [!DNL Brands] zuzuweisen, fügen Sie sie der neu erstellten Benutzergruppe hinzu.

>[!NOTE]
>
>Sie müssen mindestens einen Benutzer zu dieser Benutzergruppe hinzufügen, bevor Sie die Gruppe zu Ihrem Projekt hinzufügen.

**So fügen Sie Benutzer zur Benutzergruppe hinzu**:

1. Navigieren Sie in der _Admin Console_ zu **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzergruppen]**.

1. Select : Der Name der Benutzergruppe, die Sie zuvor erstellt haben. Das Popup-Fenster _Benutzer zu dieser Benutzergruppe hinzufügen_ wird geöffnet.

1. Fügen Sie einen neuen oder vorhandenen Benutzer anhand des Benutzernamens oder der E-Mail-Adresse hinzu. Wenn Sie einen Namen oder eine E-Mail-Adresse für einen vorhandenen Benutzer eingeben, wird dieses Feld automatisch mit übereinstimmenden Namen für bekannte Benutzer ausgefüllt, die zu dieser IMS-Organisation gehören. Erfahren Sie mehr über das Verwalten von Benutzergruppen in [Benutzergruppen verwalten](https://helpx.adobe.com/de/enterprise/using/user-groups.html) im _Administrationshandbuch für Unternehmen und Teams_.

Benutzern werden die Berechtigungen [!DNL Brand] zum Erstellen, Bearbeiten und Veröffentlichen von Adobe GenStudio-System-Managern gewährt, wenn sie der Gruppe hinzugefügt werden. Benutzende erhalten auch eine automatisierte E-Mail-Einladung zum Bearbeiten des Adobe GenStudio for Performance Marketing [!DNL Brands]-Projekts.

## Schritt 4: Erstellen eines [!DNL Brands]-Projekts

Ein _Projekt_ bietet einen Speicherort, an dem ausgewählte Benutzer Assets speichern können - in diesem Fall [!DNL Brands] Assets.

**So erstellen Sie ein [!DNL Brands]-Projekt über die Registerkarte _Speicherung_**:

1. Navigieren Sie zur Registerkarte _Speicher_ in der Admin Console.

1. Klicken Sie in der Seitennavigation auf **[!UICONTROL Projekte]**. Die Registerkarte _Projekte_ wird geöffnet.

1. Klicken Sie auf **[!UICONTROL Projekt erstellen]**. Das Popup-Fenster _Neues Projekt_ wird geöffnet.

1. Geben Sie `Adobe GenStudio Brands` in das Feld „Projektname“ ein. Geben Sie diesen Projektnamen genau so ein, wie er hier angezeigt wird. Verwenden Sie keine zusätzlichen Leerzeichen oder ändern Sie die Groß-/Kleinschreibung.

1. Wählen Sie **[!UICONTROL Erstellen]** aus. Das Popup-Fenster _Zum Projekt einladen_ wird geöffnet.

Siehe [Projekte verwalten](https://helpx.adobe.com/de/enterprise/using/projects-in-business-storage.html) im _Administrationshandbuch für Unternehmen und Teams_.

## Schritt 5: Benutzergruppe zum Projekt einladen

Sie können jetzt die soeben erstellte Benutzergruppe zum Projekt `Adobe GenStudio [!DNL Brands]` hinzufügen.

**So laden Sie die Benutzergruppe zum neu erstellten Projekt ein**:

1. Fügen Sie im Popup _Zum Projekt einladen_ die soeben erstellte Benutzergruppe zu diesem Projekt hinzu.

1. Wählen Sie die Option **Kann** Berechtigungen bearbeiten aus.

1. Klicken Sie auf **[!UICONTROL Einladen]**.
