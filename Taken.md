# Taken

<a href="https://nl.wikipedia.org/wiki/Steen_van_Rosetta"><img alt="Steen van Rosetta (Bron: Wikipedia)" align="right" src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/23/Rosetta_Stone.JPG/260px-Rosetta_Stone.JPG" /></a>

## Onderwerp Rosetta

De [Steen van Rosetta](https://nl.wikipedia.org/wiki/Steen_van_Rosetta) stelde archeologen in staat te beginnen met het ontcijferen van Egyptische hiëroglyphen.

In deze taak worden woorden of uitdrukkingen in verschillende talen naast elkaar gezet in een tabel. We kunnen dat een _Rosetta-tabel_ noemen, als we het kind een naam willen geven. Het concept is makkelijk te begrijpen en biedt toch genoeg mogelijkheden om kennis te maken met een aantal mogelijkheden van C#.

Er zijn verschillende manieren waarop een tabel kan voorgesteld worden. Er zijn ook verschillende manieren om een tabel te bewerken:

 * tekstdocument met door tabs gescheiden kolommen
 * De interne voorstelling in C#
 * Excel-werkblad
 * HTML-document met tabel
 * Markdown-opmaak
 * Tabel in een word-document
 * Serialisatie en deserialisatie in XML
 * Serialisatie en deserialisatie in JSON
 * Opslaan in een databank: bv SQLite en SQL Server

Naast omzetten van en naar verschillende formaten kunnen we de gegevens op verschillende manieren inpakken en bewerken:

 * Zip
 * Versturen over het netwerk via TCP of UDP
 * Voorstellen en bewerken van de tabel in WPF
 

### Taak Rosetta 1

 - Maak een console-applicatie in Repl.it of in Visual Studio
 - Het programma start met te vragen naar welke talen je wil gebruiken:
   - Laat de gebruiker talen ingeven tot die "STOP" heeft ingegeven
 - Na het invoeren van de talen is het tijd om de woorden of uitdrukkingen in te geven. Laat die ook lijn per lijn ingeven, telkens 1 woord of uitdrukking in alle talen
 - Zorg dat het ingeven van woorden of uitdrukkingen op de een of andere manier kan worden beëindigd.
 - Na het beëindigen van ingave van woorden of uitdrukkingen: geef alles weer op de console-uitvoer.
   - Eerste lijn: alle talen, met een tab van elkaar gescheiden
   - Volgende lijnen: alle uitdrukkingen, met een tab van elkaar gescheiden

### Taak rosetta 2

Maak gebruik van de klasse `RosettaTabel`, die je in een aparte class library implementeert, in plaats van `List<string>` voor de talen.

Breid de implementatie van `RosettaTabel` uit om ook de woorden in verschillende talen te kunnen toevoegen.

### Taak rosetta 3

Maak een console-applicatie waarmee je een rosetta-tabel in tekstformaat kan opslaan en openen.

    rosetta.exe <invoer> <uitvoer>

leest van _invoer_ en schrijft naar _uitvoer_.
Als _invoer_ "-" is, lees je van standaardinvoer, zoals in de eerste opdracht. Als _uitvoer_ "-" is, schrijf je naar standaarduitvoer, zoals in opdracht 1.

Als je niet naar de standaarduitvoer schrijft, open je het bestand met `Process.Start(...)`

### Taak Rosetta 4

Maak een html-bestand waarvan de inhoud een Rosettatabel voorstelt in een html-tabel.

Gebruik HtmlAgilityPack om de tabel te lezen.

### Taak Rosetta 5

Maak een implementatie van de interfaces in het project `Rosetta.Interfaces`:

 * Maak een project `Rosetta.Impl`
   * Projecttype: .NET Standard 2.0 class library
   * RosettaTabel is hier de enige publieke klasse.
   * RosettaTabel implementeert de interface `IRosettaTabel`
   * Gebruik overal de namespace `Rosetta.Impl`
 * Maak een project `Rosetta.IO`
   * Projecttype: .NET Standard 2.0 class library
   * RosettaIoFactory is hier de enige publieke klasse, en implementeert `IRosettaIoFactory`
   * Gebruik overal in het project de namespace Rosetta.IO.

## Onderwerp Todo-lijsten

Gebruik een databank om een WPF-applicatie met TODO-lijsten te implementeren.

![ontwerp GUI todo-lijsten](https://github.com/SyntraWest/CSharp2-20-21/raw/master/TodoLijst/ontwerp%20GUI.svg)

## Onderwerp torens van Hanoi

Je krijgt een opdracht in je private repository. De opdracht is om alle unit tests te laten slagen.




