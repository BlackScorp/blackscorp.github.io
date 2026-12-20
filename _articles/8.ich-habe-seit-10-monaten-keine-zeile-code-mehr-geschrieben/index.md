---
comments_key: 8-ich-habe-seit-10-monaten-keine-zeile-code-mehr-geschrieben
title: "Ich habe seit 10 Monaten keine Zeile Code mehr geschrieben"
published: true
date: 2026-12-20
permalink: /blog/ich-habe-seit-10-monaten-keine-zeile-code-mehr-geschrieben/
image: header.webp
image_width: 1152
image_height: 864
image_mobile: header-mobile.webp
image_tablet: header-tablet.webp
image_preview: header-preview.webp
image_preview_width: 480
image_preview_height: 360
image_alt: "KI-generiertes Bild: Ein Blechroboter mit Bauhelm mauert Ziegelsteine auf, daneben stehen ein Eimer Mörtel und ein Spaten."
image_ai_generated: true
summary: "Seit Februar 2026 schreibe ich kaum noch selbst Code: Claude löst meine Tickets. Warum das mit meiner gewachsenen Codebasis klappt und bei einem privaten KI-Spiel nicht, erzähle ich hier."
description: "Zehn Monate ohne eigene Codezeile: Ich habe meine Tickets in Jira von Claude lösen lassen und mit AGENTS.md Regeln nachgeschärft. Ein privates Spielprojekt zeigt dagegen, warum eine KI ohne Fundament und Anleitung spezialisiert und teuer baut – und was das für den Arbeitsmarkt bedeutet."
keywords: [KI Code schreiben, AGENTS.md, Claude Coding Agent, KI im Entwickleralltag, KI Agent Anleitung, Einarbeitung Codebasis, Codebasis Struktur, Tokenpreise, KI und Arbeitsmarkt, KI ohne Anleitung, Open Weight Modelle, Spezialisierung und Generalisierung]
tags: [ki, coding, agents, arbeitsmarkt]
---


Im Februar 2026 habe ich irgendwann die letzte Zeile Code geschrieben, ohne es zu merken. Die erste Zeile Code habe ich 2004 während meiner schulischen Ausbildung in Basic geschrieben.

## Der Anfang
Im Februar begann ich meinen normalen Arbeitstag und direkt morgens früh, als ich die E-Mails prüfte, sah ich eine Einladungs-E-Mail von Anthropic. Die Firma hat für mich einen Team-Account angelegt und ich sollte die Registrierung abschließen, um Claude nutzen zu können. Dazu gab es eine Slack-Nachricht, dass wir ab jetzt mehr Claude einsetzen sollten.

Zunächst war ich natürlich skeptisch, vorher hatte ich nur etwas Erfahrung mit ChatGPT und Junie von JetBrains, die Ergebnisse waren zwar okay, aber für komplexere Aufgaben reichte es doch nicht.

Da es jetzt eine Arbeitsanweisung war, dachte ich mir, ich beginne erstmal mit einfachen Tickets. Dabei habe ich mir die Tickets ausgesucht, die sehr gut beschrieben waren. Jeder Entwickler, der mit meiner Codebasis schon mal gearbeitet hat, könnte da auch ohne Probleme das Ticket lösen. Und natürlich hat die KI das komplett gelöst.

Als Nächstes wollte ich komplexere Themen angehen. Die Themen wurden natürlich auch gelöst, aber manchmal war es zu vereinfacht umgesetzt, Teile von meinen Vorlagen im Code hat die KI nicht erkannt. Nach einem zweiten Prompt ging das dann aber. Der Fehler wiederholte sich und dann ist mir eingefallen, dass es doch die AGENTS.md gibt, wo man Regeln oder Hinweise reinschreiben kann, um die KI etwas zu leiten.

Ab hier war das nur noch eine ständige Feedback-Loop. Ich habe der KI alle meine Aufgaben nach und nach gegeben und dabei im Code geschaut, was übersehen wurde, ob es an meinem Prompt lag oder eher an fehlenden Regeln. Nach ca. einer Woche habe ich dann den Stand erreicht, bei dem die KI alles so geschrieben hat, wie ich es auch umsetzen würde.

Das ging dann einige Monate in rasender Geschwindigkeit weiter, bis ich nur noch ein Ticket in meinem Jira Board hatte. Die Zahl 1 im Backlog zu sehen war echt ein merkwürdiges Gefühl. Seit Jahren stand da mehr als 200 offene Tickets und man hatte das Gefühl, es kommen jede Stunde weitere dazu, und plötzlich steht da eben nur noch eine 1.

Ab hier hatte ich nicht mehr das Gefühl, ständig Feuer löschen zu müssen und hatte endlich Zeit, mich um Unit Tests, Behat Tests und flaky Pipelines zu kümmern. Und ab und zu kam dann hier und da ein Bug Report. Die Arbeit fühlt sich ausgeglichen an.

## Erfahrung der Anderen
In den 10 Monaten war ich auch auf LinkedIn aktiv und da habe ich natürlich einige Beiträge zum Thema KI mitgelesen. Es gab da Beiträge von "Alles was KI produziert ist Schrott" bis hin zu "KI kann besser programmieren als ich".

Natürlich wollte ich jetzt andere Experimente mit der KI machen, um zu verstehen, worüber die Leute schreiben.

Ich habe also angefangen, ein Spiel zu entwickeln, und dabei habe ich mich in die Rolle eines Nicht-Entwicklers versetzt. Ich habe keine Guidelines oder Rules der KI vorgegeben, sondern einfach nur gesagt, was ich erreichen will. Es ist auch eine spielbare Demo am Ende rausgekommen, [im ersten Teil meines Godot-Projekts](/blog/erstes-spiel-mit-godot-roguelike-prototyp/) sieht man das Video dazu.

Wenn man sich aber das Projekt in der Game Engine anschaut, dann sieht es so aus

{% include article-image.html src="godot-demo-project.webp" width="1920" height="1080" alt="Screenshot des Godot-Editors mit dem Demo-Projekt: links der Szenenbaum mit der Szene Arena, darunter das Dateisystem mit einigen Szenen und Skripten" %}

Ein erfahrener Entwickler würde sofort sehen, dass da keine Elemente von der Game Engine benutzt wurden, alles stand in einer Datei. Es gibt keine Struktur, jede weitere Änderung würde nur noch mehr Probleme verursachen.

Wenn also jemand sich heute ein Tool von der KI entwickeln lässt und hatte vorher noch nie programmiert. Der baut sich ein Tool ohne ein Fundament auf. Jede weitere Änderung wird auf Dauer ein stärkeres Modell benötigen und wird immer mehr und mehr Tokens verbrauchen. Ohne eine vernünftige Basis kommt man in eine Spirale, wo man immer stärkere und bessere Modelle benötigt für jede Kleinigkeit.

Neulich hat der Streamer XQC mehrere Spiele mit der KI entwickelt, man hat da ziemlich gut gesehen, dass es zwar grundlegend möglich ist. Jedoch hat er in einer Woche ca. 25.000 $ an Tokens verbrannt. Ein erfahrener Entwickler würde mit weniger Tokens an das selbe Ergebnis kommen. Das beantwortet auch die Frage, wieso man heutzutage noch Entwickler braucht, wenn jeder seine eigene Software bauen kann.

Wieso hat es dann bei mir auf der Arbeit so gut funktioniert und privat gar nicht?

Mein Code auf der Arbeit wurde initial von mir ohne KI entwickelt. Es war bewusst so ausgelegt, dass ich als Mensch es gut warten und erweitern kann. Und das, was für einen Menschen einfach zu verstehen ist, ist für die KI eben noch einfacher.

Als ich meinen Code geschrieben habe, wusste ich ja schon, dass da später Dinge dazu kommen würden. Also habe ich an einigen Stellen Interfaces eingebaut, abstrakte Klassen und Events.

Noch vor der KI gab es ein Spektrum, wie du deine Software programmieren kannst. Du konntest etwas spezialisiert entwickeln oder etwas generalisiert. Spezialisierte Entwicklung war oft einfacher umzusetzen, dafür war es schwer erweiterbar. Die generalisierte Entwicklung war schwerer umzusetzen, weil du an alles denken musstest, was in der Zukunft kommen könnte. Generalisierung führte auch oft zum Overengineering. Die Kunst bestand also meistens darin, einen guten Mittelweg zu finden.

Wenn die KI nicht geleitet wird, entwickelt sie spezialisierte Software. Du hast ihr eine Aufgabe gegeben, und sie entwickelt es so einfach wie es geht. Hauptsache das Ziel ist erreicht. Ich wollte eine spielbare Demo, die habe ich bekommen. Die KI wusste zu dem Zeitpunkt ja nicht, dass es nur ein kleiner Teil vom Spiel ist und dass da viel viel mehr dazu kommen würde. Woher auch? Ich habe ihr das nicht gesagt.

Ich glaube, dass es so gut mit meinem Code funktioniert hat, ist auch der Grund, wieso der Arbeitsmarkt gerade so schlecht ist. Die meisten Unternehmen haben bereits eine Software, die seit Jahren läuft, und große Teile davon wurden ohne KI für Menschen entwickelt.

Ein guter Entwickler konnte sich einen vorhandenen Code anschauen und ihn abstrakt in Komponenten und Zusammenhängen zwischen den Komponenten verstehen. Je besser man in der Lage war, die Struktur zu verstehen, desto geringer war die Einarbeitungszeit in der Firma.

Die KI kann nun diese Aufgabe komplett übernehmen. Wenn ein Code vorliegt, erkennt die KI sehr gut die Strukturen und kann ohne Probleme den vorhandenen Code mit vorhandenen Mitteln erweitern.

Es ist natürlich nur der aktuelle IST-Zustand im Jahr 2026, vielleicht wird sich das in der Zukunft noch verändern.

## Arbeitsmarkt heute

Was muss also ein guter Entwickler heutzutage mitbringen?

Einarbeitung in vorhandene Codebasis ist nicht mehr gefragt, man kann sich die komplette Architektur als Diagramm von der KI generieren lassen.

Neue Features oder Bugfixes können auch mittlerweile im vorhandenen Code sehr einfach gefixt werden. Man benötigt nicht mehr so viele Entwickler wie früher für diesen Task.

Das Einzige, was noch übrig bleibt, wäre wirklich die Anpassung der AGENTS.md, Skills und MCPs. Ein guter Entwickler muss meiner Meinung nach vorhersehen, was die KI eventuell erzeugen würde.

Er muss beim Prompten wissen, welche Informationen würden zum richtigen Ergebnis führen und die KI nicht verwirren. Ziel ist immer noch, einen Mittelweg zwischen Spezialisierung und Generalisierung zu finden.

Er muss Workflows, Skills und Review-Prozesse definieren können. Leider ist es so, dass diese Aufgabe meistens diejenigen umsetzen können, die eh schon jahrelang mit der Software gearbeitet haben.

Das heißt, es gibt eigentlich nicht so viel Need für neue Entwickler generell und Entwickler ohne Berufserfahrung haben es dadurch noch mehr Schwierigkeiten.

Das Einzige, was den Arbeitsmarkt retten würde, wären stark erhöhte Tokenpreise. Aktuell lösen wir jede Kleinigkeit mit der KI. Man könnte sich hinsetzen und eine hybride Lösung entwickeln, es lohnt sich aber aktuell nicht.

Man könnte es so vergleichen, wie wenn ich mit meinem riesen SUV zum Rewe fahren würde, um einzukaufen. Und der Dieselpreis würde bei 1 Cent pro Liter liegen. Ich könnte 500 Meter zu Fuß gehen, es ist aber bequemer, in das Auto einzusteigen, und es kostet ja auch nichts, das zu tun. Zu Hause angekommen, fällt dir auf, dass du die Äpfel vergessen hast, also fährst du noch mal hin. Ja, es ist eine Verschwendung von Ressourcen, aber es kostet ja für dich nichts, also hast du keinen Grund, sich Alternativen auszudenken.

Es gibt zwar lokale Modelle, die man auf firmeneigener Serverinfrastruktur betreiben kann. Das wird aktuell aber selten in Betracht gezogen bei den aktuellen Preisen.

## Fazit

Nicht-Entwickler, die plötzlich ihre eigenen CMS, ERP etc. bauen, wissen aktuell nicht, dass ihr Software-Fundament nicht stabil ist. Auf Dauer wird es immer schwieriger sein, neue Features einzubauen und dabei Tokens zu sparen.

Solange die Tokens so günstig sind, gibt es auch keinen Anlass dazu. Der Preis der Tokens bestimmt auch aktuell den Arbeitsmarkt.

Eine vorhandene Codebasis reicht als Fundament und die KI kommt super damit zurecht. Ein paar wenige Kleinigkeiten lassen sich durch Skills und weitere Markdown-Dateien korrigieren.

Open Weight Modelle sollten nicht unterschätzt werden, die funktionieren gerade auch super mit vorhandenem Code.

Bei neuen Projekten muss man gerade am Anfang sehr viel die KI unterstützen, um eine solide Basis aufzubauen. Sobald diese steht, ist alles wesentlich einfacher.

Auf Dauer werden vermutlich die Tokenpreise steigen und wir werden eine hybride Lösung entwickeln müssen, wo die teuren Modelle die Planung umsetzen, während die Open Weight Modelle auf eigener Serverinfrastruktur die einfachen Tasks des Plans ausarbeiten.

Entwickler, die komplett aus Überzeugung auf die KI verzichten, werden am meisten Schwierigkeiten haben, es macht wirtschaftlich gesehen keinen Sinn, den Code per Hand zu schreiben. Die wenigsten Unternehmen werden es heutzutage noch machen.
