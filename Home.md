# ShortTitleGenerator

[Download-Link](https://github.com/Jay-Squared/CitaviAddOns/releases/download/20200620/ShortTitleGenerator.dll)

Dieses AddOn ersetzt die Citavi-interne Logik zur Erstellung der Kurztitel. Das AddOn erwartet, dass im Ordner „Custom Citation Styles“ ein Zitationsstil namens „ShortTitleGenerator.ccs“ bereitgestellt wird. Das AddOn nutzt dann die jeweiligen Vorlagensets für das Literaturverzeichnis, um den Kurztitel zu generieren. So lässt sich ein eigenes Kurztitelschema erstellen.

Was bei Verwendung des AddOns ggf. wichtig ist, ist es, das Titelfeld sinnvoll zu kürzen. Das lässt sich etwa erreichen, indem die Komponente, welche das Titelfeld ausgibt, zu einer [programmierten Komponente](https://www1.citavi.com/sub/manual6/de/index.html?cse_programmable_components.html) wird. Folgender Programmcode etwa löscht Artikel am Anfang des Titels und kürzt den Titel dann nach dem letzten Wort, dessen Wortende noch vor dem 35. Zeichen innerhalb des Titels liegt. Damit ist gewährleistet, dass der Titel niemals länger als 35 Zeichen lang wird.