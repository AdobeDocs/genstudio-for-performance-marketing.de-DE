---
title: Adobe GenStudio for Performance Marketing-Benutzerrollen und -Berechtigungen
description: Erfahren Sie mehr über Benutzerrollen und Berechtigungen in GenStudio for Performance Marketing.
level: Beginner
feature: Generative AI, Guidelines
role: Admin
exl-id: 33ebcf9c-e5f8-4011-b449-5f73d151f221
TQID: https://experienceleague.adobe.com/H1MbYm5RniRbZBous-F4nBi-2h5RD1AG4IgydlP22-c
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
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: e3878dde-4b87-4290-9e81-ed7ee6eb83fe
    internal-label: Experiences
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 10%
---
# Benutzerrollen und -berechtigungen

Das Erstellen und Bereitstellen moderner Marketing-Kampagnen erfordert die Zusammenarbeit von Stakeholdern mit unterschiedlichen Zuständigkeiten und Fähigkeiten. _Benutzerrollen_ steuern den Zugriff von Stakeholdern auf die vielen Funktionen von GenStudio for Performance Marketing. Die zugewiesene Benutzerrolle bestimmt die Aufgaben, die Sie auf dieser Plattform ausführen können. Ein Adobe-Systemadministrator weist Ihnen eine Rolle im GenStudio-Produktprofil in der Adobe Admin Console zu. Ihre Begrüßungs-E-Mail identifiziert Ihre zugewiesene Rolle.

>[!NOTE]
>
>Die administrativen Beschreibungen und Standardberechtigungstabellen auf dieser Seite beschreiben Organisationen ohne projektbasierte Zugriffssteuerung. Für Organisationen mit aktivierten Funktionen können Sie auch den [Projektkontext und -zugriff](#project-access) überprüfen. Verwenden Sie die veralteten Beschreibungen nicht als vollständiges Autorisierungsmodell für das Projekt.

>[!NOTE]
>
>Bevor Benutzende für diese Rollen bereitgestellt werden, muss in der Adobe Admin Console ein Adobe-Systemadministrator ernannt werden, um einmalige Einrichtungsaufgaben durchzuführen. Diese Adobe-Administratorrolle funktioniert nur im Kontext der Adobe Admin Console. Es hat keine Rolle in der GenStudio for Performance Marketing Platform-Oberfläche. Ein Adobe-Systemadministrator, der Berechtigungen für den System Manager benötigt, muss sich selbst als GenStudio-Systemmanager in der Adobe Admin Console bereitstellen. Siehe [GenStudio for Performance Marketing bereitstellen](product-provisioning.md).

## Adobe-Systemadministrator im Vergleich zu GenStudio System Manager

Diese Benutzerrollentitel mögen ähnlich aussehen, sie identifizieren jedoch eindeutige Rollen, die Berechtigungen in verschiedenen Umgebungen bereitstellen.

**Adobe-Systemadministratoren** verfügen über Power User-Privilegien in der Adobe Admin Console und führen alle User-Management-Aufgaben aus, z. B. das Hinzufügen oder Löschen von Benutzern. Diese Systemadministratorrolle gewährt keine Berechtigungen in der GenStudio for Performance Marketing-Anwendung, was erklärt, warum Adobe-Systemadministratoren keine Lizenz für GenStudio benötigen. Adobe-Systemadministratoren verwenden in der Regel die Admin Console, um Benutzerkonten aus GenStudio-Bereitstellungen hinzuzufügen und zu löschen und Berechtigungen oder Berechtigungen von einzelnen Benutzenden oder Benutzergruppen zuzuweisen oder zu entfernen.

**GenStudio-Systemmanager** sind Hauptbenutzer in GenStudio for Performance Marketing, haben jedoch keine Berechtigung zum Ausführen von Aufgaben in Adobe Admin Console. Diese System Manager-Rolle erfordert eine GenStudio-Produktlizenz und entspricht einem Power User in der [Adobe GenStudio for Performance Marketing-Produktbeschreibung](https://helpx.adobe.com/de/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html). GenStudio-Systemmanager verfügen über volle Berechtigungen für GenStudio for Performance Marketing-Funktionen, einschließlich der Erstellung, Löschung, Aktualisierung und Veröffentlichung von [!DNL Brands], [!DNL Persona] und [!DNL Product]. [Adobe GenStudio for Performance Marketing-Produktbeschreibung](https://helpx.adobe.com/de/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html) erläutert, wie GenStudio-Benutzerrollen mit Produktlizenzen zusammenhängen.

Siehe [Administratorrollen](https://helpx.adobe.com/de/enterprise/using/admin-roles.html#enterprise) im _Administrationshandbuch für Unternehmen und Teams_.

## Berechtigungen

_Berechtigungen_ erteilen die Berechtigung, bestimmte Aufgaben auszuführen und auf geschützte Ressourcen zuzugreifen. Berechtigungen werden in der Benutzerrolle innerhalb des Produktprofils definiert und Benutzer erhalten diese Berechtigungen, wenn sie dieser Rolle zugewiesen werden.

>[!IMPORTANT]
>
>Fügen Sie keine neuen Produktprofile hinzu und bearbeiten oder löschen Sie sie nicht. Eine Änderung der Standardproduktprofile kann Ihre GenStudio for Performance Marketing-Bereitstellung ernsthaft stören.

## Benutzerrollen

Diese Vielfalt an organisatorischen Rollen wird durch drei Typen von GenStudio for Performance Marketing-Benutzerrollen unterstützt. Berechtigungen sind auf jeden dieser Benutzertypen zugeschnitten und unterstützen die Verantwortlichkeiten der einzelnen Benutzer in der Marketing-Organisation. Diese drei Benutzerrollentypen sind:

* **GenStudio-Editoren** verwenden [!DNL GenStudio for Performance Marketing], um Marketing-Kampagnen-Assets zu erstellen, eine Inhaltsüberprüfung und -genehmigung anzufordern und genehmigte Entwürfe dieses Inhalts zu veröffentlichen. In Organisationen mit projektbasierter Zugriffssteuerung ist ein Asset beim Speichern in [!DNL Content] nicht für jeden Benutzer in der Organisation verfügbar. Editoren sind Hauptbenutzer in [!DNL GenStudio for Performance Marketing].

* **GenStudio-Mitwirkende** sind die größte Auswahl an GenStudio for Performance Marketing-Benutzenden. Mitwirkende können Inhalte anzeigen und genehmigen und sind ein wesentlicher Teil des Workflows, der sicherstellt, dass die von Ihnen generierten Inhalte den Anforderungen und Standards Ihres Unternehmens entsprechen. GenStudio-Mitwirkende sind _Mitwirkende_ in GenStudio for Performance Marketing.

* **GenStudio-Systemmanager** verfügen über die umfassendsten Berechtigungen innerhalb von GenStudio for Performance Marketing. Systemmanager führen die grundlegende Onboarding-Aufgabe aus, nämlich die Festlegung der grundlegenden Leitplanken für die Erstellung und Bereitstellung von Kampagnen-Assets. Die System-Manager implementieren diese Leitplanken, indem sie marken- und organisationsspezifische Informationen wie [Markenrichtlinien](./guidelines/overview.md) hochladen. System-Manager sind berechtigt, [!DNL Brands] zu erstellen und zu veröffentlichen, verfügen jedoch nicht über Administratorrechte für Benutzer. GenStudio-Systemmanager sind Power-User in GenStudio for Performance Marketing.

### GenStudio-Editoren

_Bearbeiter_ oder Ersteller von Inhalten verwenden Markenrichtlinien und Kampagnenressourcen, um Marketing-Assets und -Erlebnisse zu erstellen. Ihre Produktrolle gewährt keine Berechtigungen für die Erstellung oder Veröffentlichung von Marken. [!DNL GenStudio for Performance Marketing] unterstützt die schnelle Erstellung von Hunderten von Inhalten. Diese Benutzer können Inhaltsfragmente oder ganze Erlebnisse generieren, die genehmigte Inhalte für bestimmte Marketing-Kampagnen orchestrieren.

Bearbeiter interagieren mit GenStudio for Performance Marketing-KI-Technologien für generative KI über _eine Eingabeaufforderung_. Die Eingabeaufforderungsschublade auf der Arbeitsfläche bietet Tools zum Platzieren von Eingabeaufforderungen im Kontext der Richtlinien einer bestimmten Kampagne. Daher hängen die Qualität und der Erfolg der generierten Inhalte teilweise von der Qualität der von Ihrem Unternehmen hochgeladenen Markenrichtlinien und der Spezifität Ihrer Eingabeaufforderung ab. Siehe [Effektive Eingabeaufforderungen schreiben](effective-prompts.md).

In der folgenden Tabelle werden die standardmäßigen Editor-Berechtigungen angezeigt:

| Funktion | Erstellen | Aktualisieren | Löschen | Ansicht |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | nein | nein | nein | ja |
| [!DNL Campaigns] | ja | ja | ja | ja |
| [!DNL Content] | ja | ja | ja | ja |
| [!DNL Create] | ja | ja | ja | ja |
| [!DNL Insights] | Kann nur Connectoren konfigurieren |    |     | ja |
| [!DNL Personas] | ja | ja | ja | ja |
| [!DNL Products] | ja | ja | ja | ja |
| [!DNL Reviews and approvals] | ja | ja | ja | ja |
| [!DNL Templates] | nein | nein | nein | ja |

In Organisationen ohne projektbasierte Zugriffssteuerung können GenStudio-Systemmanager Bearbeitern die Berechtigung zum Bearbeiten und Löschen einer [!DNL Brand] erteilen.

### GenStudio-Mitarbeiter

_Mitwirkende_ können Assets in GenStudio for Performance Marketing anzeigen, diese Assets jedoch nicht erstellen, bearbeiten oder löschen. Mitarbeiter sehen beispielsweise die Meldung &quot;*Sie haben keinen Zugriff auf diesen Inhalt*&quot;, wenn sie versuchen, auf [[!DNL Create]](/help/user-guide/create/overview.md) zuzugreifen.

Zu den Mitwirkenden gehören Stakeholder, die für den Erfolg des Überprüfungs- und Genehmigungsprozesses für Inhalte von entscheidender Bedeutung sind, aber keine Inhalte erstellen oder direkt bearbeiten müssen. Juristen und Manager von Kreativen sind Beispiele für potenzielle Mitarbeiter. GenStudio for Performance Marketing-Mitwirkende sind möglicherweise berechtigt, Assets in anderen Creative Cloud-Produkten zu erstellen und anzuzeigen.

In der folgenden Tabelle werden die standardmäßigen Collaborator-Berechtigungen angezeigt:

| Funktion | Erstellen | Aktualisieren | Löschen | Ansicht |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | nein | nein | nein | ja |
| [!DNL Campaigns] | ja | ja | ja | ja |
| [!DNL Content] | nein | nein | nein | ja |
| [!DNL Create] | nein | nein | nein | ja |
| [!DNL Insights] | nein | nein | nein | ja |
| [!DNL Personas] | ja | ja | ja | ja |
| [!DNL Products] | ja | ja | ja | ja |
| [!DNL Reviews and approvals] | nein | nein | nein | ja |
| [!DNL Templates] | nein | nein | nein | ja |

### GenStudio-Systemmanager

_GenStudio-Systemmanager_ verfügen über den leistungsfähigsten Berechtigungssatz in GenStudio for Performance Marketing. Diese erfahrenen Benutzer führen die grundlegende Onboarding-Aufgabe aus, nämlich die Festlegung der grundlegenden Leitplanken für die Erstellung und Bereitstellung von Kampagnen-Assets. Die System-Manager implementieren diese Leitplanken, indem sie marken- und organisationsspezifische Informationen wie [Markenrichtlinien](./guidelines/overview.md) hochladen. System-Manager sind berechtigt, [!DNL Brands] zu erstellen und zu veröffentlichen, verfügen jedoch nicht über Administratorrechte für Benutzer.

In der folgenden Tabelle werden die standardmäßigen System Manager-Berechtigungen angezeigt:

| Funktion | Erstellen | Aktualisieren | Löschen | Ansicht |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | ja | ja | ja | ja |
| [!DNL Campaigns] | ja | ja | ja | ja |
| [!DNL Content] | ja | ja | ja | ja |
| [!DNL Insights] | ja | ja | ja | ja |
| [!DNL Personas] | ja | ja | ja | ja |
| [!DNL Products] | ja | ja | ja | ja |
| [!DNL Reviews and approvals] | ja | ja | ja | ja |
| [!DNL Templates] | ja | ja | ja | ja |

System-Manager können auch Vorlagen hochladen.

Unter [Erste Schritte mit Adobe GenStudio for Performance Marketing](get-started.md) finden Sie einen Überblick über vorläufige Einrichtungsaufgaben.

## Projektkontext und -zugriff {#project-access}

Bei Organisationen mit aktivierter projektbasierter Zugriffssteuerung sollten Sie Ihre Produktrolle vom Zugriff auf ein Projekt oder ein bestimmtes Element unterscheiden. Die Produktrolle beschreibt die Produktfunktionen; der Projekt- und Elementzugriff liefert den Kontext für die Arbeit, die Sie ausführen können. Verwenden Sie die obigen Standardtabellen nicht als vollständige Beschreibung von Berechtigungen im Projektumfang.

Überprüfen Sie diese unterschiedlichen Zugriffskonzepte mit Ihrem Administrator:

| Konzept | Was zu überprüfen ist |
| --- | --- |
| Produktberechtigung | Ob der Benutzer Zugriff auf [!DNL GenStudio for Performance Marketing] hat. |
| Produktrolle | Die Rolle des System Manager, Editors oder Mitarbeiters des Benutzers. |
| Projektzugriff und -rolle | Die Projekte, auf die der Benutzer zugreifen kann, und ihre vorgesehenen Berechtigungen in jedem Projekt. |
| Elementzugriff | Zugriff auf die bestimmte Ressource, die für die Aufgabe benötigt wird. |

System-Manager können Markenrichtlinien in jedem Projekt erstellen und veröffentlichen, auf das sie zugreifen können. Benutzer können veröffentlichte Marken in allen Projekten sehen, zu denen sie eingeladen sind. Dadurch werden Marken nicht für Benutzer außerhalb dieser Projekte verfügbar.

Wenn ein Projekt, ein Element oder eine Aufgabe nicht verfügbar ist, bitten Sie Ihren Administrator, den entsprechenden Zugriff zu überprüfen. Tägliche Anleitungen finden Sie unter [Arbeiten mit Projekten](work-with-projects.md) und [Migrieren zur projektbasierten Zugriffssteuerung](migrate-project-access-control.md) zur Vorbereitung des Administrators.
