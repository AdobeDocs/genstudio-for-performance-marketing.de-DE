---
title: Migrieren zur projektbasierten Zugriffssteuerung
description: Erfahren Sie, wie Administratoren den Projektzugriff vorbereiten, die Transition mit Adobe koordinieren, Ressourcenabhängigkeiten überprüfen und den Zugriff nach der Migration validieren.
level: Intermediate
role: Admin
feature: Content Management
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '1512'
ht-degree: 0%
---
# Migrieren zur projektbasierten Zugriffssteuerung

Die projektbasierte Zugriffssteuerung organisiert die Arbeit in [!DNL GenStudio for Performance Marketing] um die Projekte herum, auf die Benutzende zugreifen können. Planen Sie für eine bestehende Organisation sowohl den ersten Übergang als auch eine spätere Neuorganisation von Inhalten.

>[!NOTE]
>
>Koordinieren Sie die Aktivierung und den Migrationsansatz mit Ihrem Adobe-Account-Team. Dieses Handbuch gilt für bestehende Organisationen, die zur projektbasierten Zugriffssteuerung übergehen, nicht für jede neue Bereitstellung.

Eine tägliche Projektauswahl, Entwurfszuweisung und [!DNL Insights]-Anleitung finden Sie unter [Arbeiten mit Projekten](work-with-projects.md). Für den Produktzugriff in einer neuen Bereitstellung beginnen Sie mit der [Produktbereitstellung](product-provisioning.md).

## Zuständigkeiten für Ersteinrichtung und Migration {#bootstrap-and-migration-responsibilities}

Die Transition besteht aus zwei Teilen mit unterschiedlichen Eigentümern:

| Phase | Besitzer | Zweck |
| --- | --- | --- |
| Ersteinrichtung | Adobe in Abstimmung mit Ihren Admins | Legen Sie das Standardprojekt und den anfänglichen Zugriff für eine vorhandene Organisation fest, bevor Sie die projektbasierte Zugriffssteuerung aktivieren. |
| Neuordnung | Ihre Administratoren und Ressourcenbesitzer, mit Adobe-Anleitung nach Bedarf | Erstellen Sie die beabsichtigte Projektstruktur, gewähren Sie Zugriff und organisieren Sie unterstützte Ressourcen neu, nachdem Sie die Abhängigkeiten überprüft haben. |

Das Standardprojekt ist ein anfänglicher Arbeitskontext, nicht eine Anforderung, jedes Objekt sofort zu verschieben. Es gibt keine Frist für die Leerung. Sie können dort Arbeit behalten und sie entsprechend den Anforderungen Ihrer Organisation umbenennen.

Gehen Sie nicht davon aus, dass alle Objekttypen bei der Ersteinrichtung physisch verschoben werden. Bestätigen Sie die Behandlung der Ressourcen Ihres Unternehmens mit Adobe und validieren Sie den Zugriff nach der Aktivierung.

Die Admin Console-Projektliste hilft Ihnen, bestehende Projekte neben Ihrer Zielstruktur zu überprüfen. Dieses Beispiel enthält ein Standardprojekt und separate Teamprojekte. Bei den angezeigten Namen handelt es sich um Beispiele, nicht um erforderliche Namen. Das alte Brands-Projekt ist keine neue Einrichtungsanforderung.

![Admin Console-Projektliste mit GenStudio-Standard, Projekt A und Projekt B](/help/assets/project-access-admin-console-projects.png){width="700" zoomable="yes"}

## Organisation vorbereiten

Identifizieren Sie vor der Aktivierung die beteiligten Personen, Ressourcen und Zugriffsgrenzen.

Wählen Sie Projekte rund um die Teams und Arbeiten, die separaten Zugriff benötigen. Ein Projekt kann Arbeiten für einen Kunden, eine Geschäftseinheit, eine Marke oder eine Region enthalten. Planen Sie die Projektmitgliedschaft getrennt von den Marken und anderen Ressourcen, die sie verwenden.

1. Bestätigen Sie die Adobe-Organisationskennungen im Umfang mit Ihrem Adobe-Konto-Team.
1. Benennen Sie den Adobe-Systemadministrator und den [!DNL GenStudio for Performance Marketing] System Manager, die die Umstellung koordinieren.
1. Definieren Sie die Zielprojektstruktur, z. B. Projekte nach Marke, Kunde oder Region.
1. Listen Sie die Benutzer und Gruppen auf, die die einzelnen Projekte benötigen, einschließlich externer Partner.
1. Inventarisieren vorhandener Marken, Produkte, Personas, Kampagnen, Assets, Erlebnisse, Vorlagen, Entwürfe und Paid-Media-Verbindungen.
1. Identifizieren Sie Abhängigkeiten zwischen diesen Ressourcen und weisen Sie Besitzer zu, um sie zu überprüfen.
1. Verständigen Sie das Aktivierungsfenster und den Validierungsansatz mit Adobe.

Workfront-Administrierende einbeziehen, wenn Ihr Unternehmen Workfront Planning verwendet. Ist dies nicht der Fall, bitten Sie Ihr Adobe-Account-Team, die entsprechende Einrichtung und den Migrationsansatz zu bestätigen, bevor Sie die Planungsressourcen umstrukturieren.

## Planen des Produktzugriffs und der Projektmitgliedschaft

Überprüfen Sie bei der Planung projektbasierter Arbeit sowohl die Produktbereitstellung als auch die Projektmitgliedschaft. Notieren Sie sich die Produktrolle und den Projektzugriff, die für jeden Benutzer vorgesehen sind.

Planen Sie Benutzergruppen für Benutzer mit denselben Zugriffsanforderungen. Überprüfen Sie die vorgesehenen Produktprofile und Projekte mit Ihrem Administrator, einschließlich direkter Benutzerzuweisungen und Gruppenmitgliedschaften. Bestätigen Sie die unterstützte Konfiguration für Ihre -Bereitstellung, bevor Sie den Zugriff ändern.

Bereiten Sie eine Zuordnung von Benutzergruppen, Produktprofilen, Projekten und geplanten Aufgaben vor. Schließen Sie für jedes Zugriffsmuster einen repräsentativen Benutzer ein. Sie sollten nicht davon ausgehen, dass eine Projektrolle allein alle Produktfunktionen ermöglicht.

System-Manager können Markenrichtlinien in jedem Projekt erstellen und veröffentlichen, auf das sie zugreifen können. Benutzer können veröffentlichte Marken in allen Projekten durchsuchen, zu denen sie eingeladen werden. Beim Durchsuchen von Projekten wird dem aktuellen Projekt nicht automatisch ein Markenverweis hinzugefügt.

Siehe [Produktbereitstellung](product-provisioning.md), [Benutzerrollen und -berechtigungen](user-roles.md) und [Verwalten von Projekten in Business Storage](https://helpx.adobe.com/de/enterprise/using/projects-in-business-storage.html) für die entsprechenden Verwaltungsaufgaben.

Überprüfen Sie im Dialogfeld **[!UICONTROL Personen einladen]** die ausgewählte Gruppe und Projektrolle, bevor Sie eine Einladung senden. Die folgenden Beispiele zeigen eine Einladung zum Editor und eine Einladung zum Kommentar.

![Dialogfeld „Personen einladen“ mit ausgewählten Projekt-A-Editoren und der Schaltfläche „Als Editor einladen“](/help/assets/project-access-invite-editor-group.png){width="600" zoomable="yes"}

![Dialogfeld „Personen einladen“ mit ausgewählten Projekt-A-Mitwirkenden und der Schaltfläche „Als Kommentar einladen“](/help/assets/project-access-invite-commenter-group.png){width="600" zoomable="yes"}

Diese Beispiele veranschaulichen Projekteinladungen, keine vollständige Matrix der Produktberechtigungen. Bestätigen Sie das beabsichtigte Produktprofil und den Projektzugriff separat mit Ihrem Administrator.

## Aktivierung von Koordinaten

Vereinbaren Sie den anfänglichen Einrichtungsumfang unter Leitung von Adobe, bevor Sie Ihre bestehende Organisation ändern.

1. Überprüfen Sie mit Adobe die vorhandenen Benutzenden, Gruppen, Produktprofile und den Ressourcenbestand.
1. Bestätigen Sie den geplanten Zugriff auf das Standardprojekt und die Eigentümerschaft.
1. Benutzerinnen und Benutzer kurz über die Projektauswahl und die Behandlung vorhandener Entwürfe informieren: Entwürfe in der Adobe Express-Arbeitsfläche werden beibehalten, mit HTML-Vorlagen erstellte Erlebnisentwürfe jedoch nicht.
1. Nachdem Adobe die Aktivierung bestätigt hat, sollten repräsentative Benutzer und Workflows überprüft werden, bevor eine umfassendere Neuorganisation gestartet wird.

Behandeln Sie erfolgreichen Administratorzugriff nicht als Beweis dafür, dass normale Benutzer über die richtigen Berechtigungen verfügen. Testen Sie mit repräsentativen Benutzern, die keine Administratorrollen haben.

## Überprüfen von Ressourcen vor der Neuorganisation

Verschiedene Ressourcen haben unterschiedliche Speicher- und Abhängigkeitsanforderungen. Bestätigen Sie den unterstützten Vorgang und die erforderlichen Berechtigungen für jeden Objekttyp, bevor Sie ihn verschieben.

| Ressource | Vorbereitung und Prüfungen |
| --- | --- |
| Benutzer und Gruppen | Erstellen Sie den Zugriff auf das Zielprojekt, bevor Sie Ressourcen neu organisieren. Überprüfen Sie, wer den Zugriff auf das Standardprojekt behalten soll. |
| Marken | Identifizieren Sie die Projekte und Benutzer, die die einzelnen veröffentlichten Marken benötigen. Verwenden Sie [Verweis hinzufügen](work-with-projects.md#share-a-brand-with-the-current-project) aus dem Zielprojekt, um eine barrierefreie Marke freizugeben, ohne sie zu verschieben. Überprüfen Sie abhängige Entwürfe und Erlebnisse, bevor Sie den Standort oder die Verweise der Marke ändern. |
| Produkte, Personas, Kampagnen und Schemas | Koordinieren Sie bei Workfront-Bereitstellungen den Arbeitsbereich und erfassen Sie Neustrukturierungen mit Ihrem Workfront-Administrator und Adobe. Gehen Sie nicht davon aus, dass durch eine Inhaltsverschiebung auch verknüpfte Planungsdatensätze migriert werden. |
| Assets und Erlebnisse | Überprüfen Sie den Zugriff auf das Zielprojekt und die erforderlichen Marken- und Planungsressourcen. Überprüfen des Inhalts und der Metadaten nach jeder unterstützten Verschiebung. |
| Vorlagen | Überprüfen Sie die Verfügbarkeit im vorgesehenen Erstellungs-Workflow. Gehen Sie nicht davon aus, dass beim Verschieben eines Erlebnisses auch dessen Vorlage verschoben oder die Vorlagenfreigabe geändert wird. |
| Entwürfe | Vorhandene Entwürfe in der Adobe Express-Arbeitsfläche werden durch die Speichermigration beibehalten und müssen möglicherweise einem Projekt zugewiesen werden. Vorhandene Entwürfe von Erlebnissen, die mit HTML-Vorlagen erstellt wurden, werden nicht beibehalten und sind nach der Speichermigration nicht mehr verfügbar. |
| Verbundene Konten | Überprüfen Sie verbundene Konten, die dem Projekt zugewiesen sind oder in [!DNL GenStudio for Performance Marketing] verfügbar sind. [Zuweisungen von verbundenen Konten](work-with-projects.md#connected-accounts-across-projects) gelten für Insights und Activate. Gehen Sie nicht davon aus, dass durch Verschieben von Inhalten der Zugriff auf verbundene Konten oder der Berichtsverlauf übertragen wird. |

### Überprüfen eines vorgeschlagenen Verschiebevorgangs

Bevor Sie eine Marke oder einen Inhalt verschieben, notieren Sie sich deren aktuellen Speicherort und das vorgesehene Ziel. Bestätigen Sie die unterstützte Methode mit Ihrem Administrator oder Ihrem Adobe-Account-Team.

Überprüfen Sie Folgendes:

* Das Zielprojekt ist vorhanden und die vorgesehenen Benutzenden und Gruppen können darauf zugreifen.
* Die Person, die den Vorgang ausführt, verfügt über die erforderlichen Berechtigungen für diesen Objekttyp.
* Erforderliche Marken, Vorlagen, Produkte, Rollen und Kampagnenaufzeichnungen stehen den vorgesehenen Benutzern zur Verfügung.
* Besitzer haben abhängige Entwürfe und Erlebnisse identifiziert.
* Die Auswirkungen des unterstützten Vorgangs auf Freigabe, Verweise, Metadaten und Zeitstempel werden verstanden.
* Sie haben sich auf ein Recovery-Konzept geeinigt, bevor Sie wichtige Ressourcen verändern.

Beginnen Sie mit einem kleinen, repräsentativen Satz und validieren Sie ihn, bevor Sie fortfahren. Gehen Sie nicht davon aus, dass eine Massenverschiebung jeden Objekttyp unterstützt, alle Abhängigkeiten beibehält oder immer rückgängig gemacht werden kann. Eine Kampagne und die damit verbundenen Ressourcen sind nicht notwendigerweise eine einzige bewegliche Einheit.

### Benutzern mit vorhandenen Entwürfen helfen

Inhabern beibehaltener Entwürfe in der Adobe Express-Arbeitsfläche mitteilen, welches Projekt für jedes Team oder jede Kampagne ausgewählt werden soll. Wenn ein aufbewahrter Entwurf in **[!UICONTROL Zuletzt verwendet]** als **[!UICONTROL Nicht zugewiesen]** angezeigt wird, sollte der Eigentümer [einem Projekt einen vorhandenen Entwurf zuweisen](work-with-projects.md#assign-an-existing-draft-to-a-project).

Vorhandene Entwürfe von Erlebnissen, die mit HTML-Vorlagen erstellt wurden, werden nicht beibehalten und sind nach der Speichermigration nicht mehr verfügbar. Das Zuweisungsverfahren gilt nicht für diese Entwürfe.

Bitten Sie die Verantwortlichen, das benannte Projekt im Dialogfeld „Zuweisung“ zu überprüfen, bevor Sie es bestätigen. Koordinieren Sie etwaige Änderungen an der Markenverfügbarkeit mit den Inhabern von Entwürfen während des Fluges.

## Validieren von Zugriff und Workflows

Validieren Sie die Ersteinrichtung unter Leitung von Adobe und jede spätere kundengeführte Neuorganisation anhand Ihres beabsichtigten Zugriffs-Designs.

1. Bestätigen Sie, dass sich repräsentative Benutzer anmelden und die benötigten Projekte sehen können.
1. Überprüfen Sie, ob Benutzer nicht auf Projekte außerhalb ihres vorgesehenen Bereichs zugreifen können.
1. Stellen Sie sicher, dass Benutzer veröffentlichte Marken in allen Projekten durchsuchen können, zu denen sie eingeladen werden, ohne Marken aus nicht zugänglichen Projekten anzuzeigen.
1. Vergewissern Sie sich, dass die erforderlichen Markenverweise zu den vorgesehenen Zielprojekten hinzugefügt werden.
1. Vergewissern Sie sich, dass Benutzer die erwarteten Inhalte, Vorlagen und Planungsressourcen finden können.
1. Testen Sie das Erstellen von Inhalten, das Öffnen eines aufbewahrten Entwurfs auf der Adobe Express-Arbeitsfläche, das Anfordern von Überprüfungen und das Speichern genehmigter Inhalte.
1. Testen Sie eine repräsentative Aktivierung und die verfügbaren [!DNL Insights] Ansichten für das gesamte Projekt mit verbundenen Konten, die dem Projekt zugewiesen sind oder in [!DNL GenStudio for Performance Marketing] verfügbar sind.
1. Vergleichen Sie Ressourcenanzahl, Metadaten, Links und Zugriff mit dem Inventar, sofern zutreffend.
1. Bestätigen Sie, dass die im Standardprojekt verbleibenden Ressourcen und Benutzer absichtlich sind.

Überprüfen Sie, ob sowohl Aufgaben ausgeführt werden können als auch welche nicht. Zeichnen Sie Zugriffsprobleme auf, bevor Sie die Migration auf weitere Teams ausdehnen.

## Hilfe erhalten

Wenden Sie sich an Ihr Adobe-Account-Team, wenn Sie nach der Umstellung Fragen zur Ersteinrichtung, nicht unterstützte Vorgänge oder fehlende Ressourcen benötigen. Schließt das betroffene Projekt, den Ressourcentyp und den Workflow ein.

Benutzer, die nicht auf ein erforderliches Projekt zugreifen können, sollten sich an den Administrator ihrer Organisation wenden. Ein Administrator sollte sowohl die Produktbereitstellung als auch die Projektmitgliedschaft überprüfen, bevor er Inhalte ändert oder neu erstellt.
