# Product Backlog

### Funktionella krav
Krav | Beskrivning | Status | Prioritet | Beroende
--- | --- | --- | --- | --- 
**1** Draggable + droppable divar | Kunna dra runt och släppa samples i kanalerna | Implementerad | Hög | -
**2** Preview knappar | Knappar för att spela upp specifikt sample | Implementerad | Hög | Beroende av krav 1
**3** Playlist/Kanaler | En playlist för uppspelning av utplacerade samples | Implementerad | Medel | 
**4** Mixer board | Skapa ett mixer board där man kan kontrollera volym/effekter på samtliga channels | Påbörjad | Låg | Beroende av krav 3
**5** Ljudhantering | Ska inte bli något delay när samples spelas i sekvens | Implementerad| Hög | Beroende av krav 3
**6** Exportera låten som en ljudfil | Exportera sin låtidé som en ljudfil | Påbörjad | Medel | Beroende av krav 3
**7** Välja tempo | Låta användaren ha möjligheten att kunna byta antalet BPM i projektet | Ej påbörjad | Låg | Beroende av krav 3
**8** Välja starttid | Kunna välja starttid vid uppspelning av kanaler för att slippa behöva lyssna från början varje gång | Implementerad | Låg | Beroende av krav 3
**9** Ljud visualisering| Ha en ljudvisualisering för varje kanal i mixerbordet | Ej påbörjad | Låg| Beroende av krav 4


### Icke funktionella krav
Krav | Beskrivning | Status | Prioritet 
--- | --- | --- | --- 
**7** En modern och simpel visuell design | CSS och bilder för att skapa en fin miljö att sitta och göra musik i | Påbörjad | Låg

**Fördjupning av kraven:**
1. Att alla sampleboxes ska vara draggable och kunna droppa dom i samtliga sample-slots. Man ska kunna byta plats mellan samples även efter att dom blivit utlagda i en kanal.
2. Att varje samplebox ska ha sin egna 'preview' alternativ så att man kan få lyssna på hur samplet låter.
3. Kunna lägga på en ljudeffekt på en hel kanal och kontrollera effekten med en control knob.
4. I playlisten som innehåller alla kanaler så ska man kunna välja att spela upp eller muta specifika kanaler och även spela upp alla kanaler samtidigt. Kunna styra volymen på ljudet via en volume knob.
5. Vid uppspelning av samples i sekvens så ska det inte vara någon märkbar liten fördröjning mellan byten av sample.

