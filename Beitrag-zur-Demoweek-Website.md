---
layout: project
title: A Thousand Channels
image: https://github.com/a-thousand-channels/a1000c-assets/blob/main/aThousandChannels_Animation_Banner.jpg?raw=true
authors: A Thousand Channels
link: https://www.a-thousand-channels.xyz/
brief: Wir bauen eine digitale Plattform für queere Geschichten im urbanen Raum.
summary: A 1000 channels ist ein Softwareprojekt. Seit September 2021 entwicklen wir eine queere Mappingplattform, mit der queere Narrationen leicht zugänglich auf einer Karte visualisiert und veröffentlicht werden können.
---

# A Thousand Channels – eine queere 🏳️‍🌈 Mapping 🌎 Plattform 🎁

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/original_073ef510c5533d10faece4f869b8dffd.jpg?raw=true" width="300" alt="Screenshot eines Whiteboards zur Ideenfindung des Projekts">

## Ein digitales Angebot um queere Geschichten zu kartieren 🧶

Seit September 2021 entwickeln wir eine Mappingplattform, mit der queere Narrationen leicht zugänglich auf einer Karte visualisiert und veröffentlicht werden können.

Die vielfältigen sozialen und politischen Aktivitäten queerer Menschen sind meist flüchtig, temporär und kein selbstverständlicher Teil des öffentlichen Bildes einer Stadt. Mit _A 1000 Channels_ ist eine Plattform entstanden, die queeren Akteur*innen, Gruppen, Projekten eine Möglichkeit bietet, von diesen Räumen und Ereignissen zu berichten und sie sichtbar zu machen.

Wir haben dabei versucht, den Prozess des Mappings aus einer queeren Perspektive zu betrachten. Grundlage war die Idee, die Darstellung einer Navigations- oder Straßenkarte zu vermeiden, sondern sie in einer reduzierten Form zu gestalten, so daß sie den Fokus auf das Zusammenspiel von bestimmten Orten und den Menschen, die diese beschreiben, setzt.

So gibt es mit unserer Plattform die Möglichkeit Beziehungen – Relations – zwischen Orten zu visualisieren und so Bewegungen, Verdichtungen und andere, manchmal nur temporäre und subjektive Beziehungen darstellbar zu machen. Auch die Anreichungen eines Ortes durch verschiedene Perpektiven – wir haben sie Annotations genannt – soll die Vielschichtigkeit in der Wahrnehmung von Orten und Ereignissen wiedergeben.

Mit unserer Plattform wollen wir einen Werkzeugkasten anbieten, der auch ohne besonderes technisches Wissen angewendet werden kann. Als Ergebnis des Mappings gibt es einen Webclient, um die Karte öffentlich nutzen zu können. Ein weiterer Fokus war die Implementierung von Funktionen zum Schutz der Privatsphäre. Eine Map-to-go Funktion erlaubt die Veröffentlichung des Mappings auf der eigenen Website.

Wir sind superhappy, dass wir im Entwicklungsprozess verschiedene Mappings integrieren konnten. Dabei wurden unsere "Baustelle" für das Kartieren eingesetzt, entwickelte Features erprobt und neue Bedürfnisse formuliert, während wir mit dem Feedback aus diesen Anwendungen unser Projekt verbessern und weiterentwicklen konnten. 

Unseren [Design- und Entwicklungsprozess](https://www.are.na/a-thousand-channels haben wir in einem Arena-Channel) dokumentiert.

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/a1000c-client-scribble.jpg?raw=true" width="250" alt="Scribble für ds Userinterface des Webclients">

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/original_d8dd8ac88e1ab2f8feaca6c0410f7430.gif?raw=true" width="250" alt="Animation eines Prototypen für die Visualisierung von Beziehung zwischen Orten">

## Ein Baukasten 🔧

Das Bild vom Baukasten ist sicherlich schon häufig bemüht worden, trotzdem scheint es uns auch hier zu passen. Wir stellen verschiedene Tools - eben Funktionen, Werkzeuge, Bausteine - zur Verfügung, die genutzt werden können. Nicht alle Optionen müssen genutzt werden: Wichtig ist uns mehr, was erzählt werden soll und was dafür gebraucht wird – oder um im Konjunktiv zu sprechen: gebraucht werden könnte.
In diesem Sinn verstehen wir den Baukasten als ein Angebot, aus dem genommen und geschöpft werden kann.

### Backend 💻

Wir haben für das Projekt das ORTE Backend eingesetzt und an die Bedürfnisse, die in unserem Konzept und dann bei den Betatests und Probeanwendungen formuliert wurden, angepaßt. Dabei haben wir die Software um Export- und Datenschutzfunktionen erweitert und die Möglichkeit geschaffen, Beziehungen zwischen Orten und Ereignissen zu visualisieren und Orte mit Medien und Anmerkungen zu verknüpfen.<br>

In einem begleitenden Wiki werden grundlegende Schritte der Benutzung erklärt. 

Die technische Entwicklung haben wir durch Tools wie Rspec, Capybara, Cypress, Rubocop begleitet und stabilisiert.

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/a1000c-maptogo-scribble.jpg" width="250" alt="Scribble für die Userinterface-Erweiterung des ORTE Backends">

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/orte%20small%20samall%20small.gif width="450" alt="Screencast des ORTE Backends mit den wichtigesten Aktionen">

### Webclient 📱

Die fertige Karte kann über ein einfaches Frontend betrachtet und veröffentlicht werden. Wir haben dazu einen Webclient konzipiert und designt, der die Karte schnell, einfach und intuitiv benutzbar macht. Dabei hilft ein innovatives UI-Design. Über verschiedene Optionen – etwa Hintergrundbild und -farbe, Auswahl einer Hintergrundkarte – können die Produzent*innen der Karte das Aussehen des Clients bestimmen. <br>
Das Ergebnis ist mobile-first, die Views lassen sich durch Swipes, Tastatur oder Mausklicks ansteuern.

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/a1000c--client-mockup-navigation.jpg?raw=true" width="300" alt="Mockup für die Navigation des Webclients">

### Datenschutz 🤭

Wir haben mehrere kleine Datenschutz-Funktionen in das Backend implementiert, u.a. eine Rasterfunktion die die Verfremdung von Bilder erlaubt, eine Funktion die automatisch Metadaten aus Bildern entfernt sowie eine experimentelle Funktion zur Verschleierung von Geodaten (etwa um die Lokalisierung von sensiblen Orten zu erschweren).

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/a1000c--backend-rasterizing2.gif?raw=true" width="300" alt="Beispiel für die Rasterung eines Fotos, hier jeweils ein Foto und davor die gerasterte Version">

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/a1000c--backend-privacy-features.jpg?raw=true" width="300" alt="Screenshot mit der Option die Privacy-Features zu aktivieren">

### Map to go 👜

Für die User*innen wollen wir eine strukturelle Abhängigkeit vermeiden, die bei der Benutzung einer Plattform im Internet (oder eines "Software-as-a-service") entsteht. Daher setzen wir am Ende eines Mappingprozess mit unserer Plattform das Angebot, die Karte "mitzunehmen". <br>
Dieses Feature haben wir Map-to-go genannt: Die eigene Karte kann schwellenniedrig als statische Website exportiert und auf dem eigenen Webspace veröffentlicht werden. (Und für technisch Versierte steht eine einfache JSON-Schnittstelle zu Verfügung, um einen eigenen Client zu erstellen und mit den Daten aus der Karte zu füttern).

### Alles zusammen 📚

Unser Wunsch war, das die Plattform intuitiv zu benutzen ist, Spaß macht und respektvoll und sensibel auf die Ansprüche der Nutzer*innen – auch hinsichtlich des Datenschutzes – eingeht. Wir hoffen, dass wir diesem Anspruch in den letzten Monaten der Projektentwicklung nachkommen konnten. 

Den Weg vom ersten Eintrag auf einer neuen Karte bis zum fertigen Webclient haben wir möglichst einfach gehalten. <br>
Die Plattform bietet aber auch Möglichkeiten, eine Karte zu erstellen und zu gestalten, die die jeweils besonderen Narrationen visuell aufgreift und umsetzt, etwa durch einen Fork unseres Webclients (eine Kopie zur eigenen Anpassung) oder die Nutzung der Daten-Schnittstelle (via JSON).<br>
Anders gesagt: Ohne viel Vorkenntnisse kann eine Karte erstellt werden; mit mehr technischen Skills oder dem Interesse, sich diese anzueignen, ist es aber auch möglich – weiterhin schnell und einfach, wie wir hoffen –  tiefer in die individuelle Gestaltung der Karte einzutauchen.

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/animationmobild-1.jpg" width="500" alt="Ein Smartphone auf einem Stativ, dahinter die Bühne auf der ein Stopptrick-Video entsteht">

## Background 🏙

Kurz zu den verwendeten Technologien und Programmen, die alle Freie und Open Source Software sind :)

* QGIS, ein desktopbasiertes Geografisches Informationsystem zur Erzeugung der Kartenhintergründe
* Leaflet, ein Javascript-basiertes Framework zur Erstellung der Webkarten
* Inkscape für die Erstellung oder Bearbeitung von Icons und Grafiken
* Ruby on Rails für das Backend, Tests mit RSpec + Capybara
* Nuxt und TailwindCSS für den Client, Test mit Cypress

> [Unsere Karten basieren auf der Mercator-Projektion](https://github.com/a-thousand-channels/ORTE-backend/wiki/Why-we-(still)-use-the-Mercator-projection-%F0%9F%97%BA%EF%B8%8F). Aus unserer Sicht stellt sie eine problematische und vermeidenswerte Form der Projektion dar. Mit ihr wird der globale Norden stark vergrößert dargestellt; diese Verzerrungen unterstützen eine euro-zentristische Sicht auf die Welt.<br>
> Wir konnten in dem von uns verwendeten Technologie-Stack nicht auf eine alternative Projektion umstellen. Es gibt aber Anzeichen dafür, dass es hier bald technologische Verbesserungen geben wird (kommerzielle GIS-Anbieter haben in der letzten Zeit entsprechende praxis-taugliche Alternativen entwickelt). Wir werden die Entwicklung für freie Werkzeuge beobachten und falls es uns möglich ist, werden wir diese auch unterstützen und implementieren.

## Wie weiter? (Ein Ausblick) 🚀

Wir holen jetzt einmal tief Luft und basteln bestimmt noch an ein paar Ecken weiter. Gleichzeitig suchen wir weitere Initiativen, die Interesse haben, unsere Plattform für ihre queeren Mappings auszuprobieren. Auf diese Kooperationen freuen wir uns und sind sehr gespannt auf die Ergebnisse. <br>
Wir werden versuchen, unser Projekt zu verstetigen, damit diese Plattform auch längerfristig erhalten und ausgebaut werden kann. <br>
Daher würden wir uns sehr über praktische oder auch finanzielle Unterstützung freuen, die uns hilft das Projekt nachhaltig zu entwickeln.

![](https://github.com/a-thousand-channels/a1000c-assets/blob/main/demoweek/AthousandchannelsHintergrund.jpg)

## Danke! 🎊

Besonderen Dank für Begleitung, Unterstützung und Feedback: Pau* Schwer, Uxía Iglesias, Abdulghaffar Tammaa, Nina Siessegger (für den Crashkurs gitbasierte Projektentwicklung), Ngọc Triệu von Simply Secure, Thomas T., Fuchs, Garabatos Atelier, die Arbeitsgruppe "Queer narratives, mapped", Marie Guthub und dem Prototype Fund sowie unsere Ansprechpersonen beim DLR Projektträger.

Wir bedanken uns für die Förderung unseres Projekts beim Bundesministerium für Forschung und Bildung (BMBF).

## Links: 🔌

Unser Website: https://www.a-thousand-channels.xyz/ <br>
Democlient:  https://a-thousand-channels.github.io/a1000c-map-client/ <br> 
Making of:    https://www.are.na/a-thousand-channels