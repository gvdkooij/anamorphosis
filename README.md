# Anamorphosis

## Wat is dit?

Deze repository is een verzameling **notities en experimenten met STL-bestanden** — het bestandsformaat waarin 3D-modellen voor 3D-printers worden opgeslagen.

Er staat geen programma in deze repository en ook geen echte `.stl`-bestanden. De STL-code staat als tekst in Markdown-bestanden, bedoeld om stap voor stap te begrijpen hoe een STL-bestand is opgebouwd.

## Wat staat erin?

| Bestand | Wat het is |
|---|---|
| `stl files in github.md` | Een opbouw in kleine stappen: van de simpelste STL die je kunt bedenken (één vlak van drie punten) via vlakken met een *normal* (voor glans) en dubbelzijdige vlakken naar een gesloten lichaam met vier vlakken. |
| `man.md` | Een STL-voorbeeld van een figuur ("man"), opgebouwd uit losse vlakken (facetten), waaronder een vierkant vlak. |

## Hoe STL hier wordt uitgelegd

De notities bouwen het formaat rustig op:

1. **Eén facet** — één driehoek van drie punten (`vertex`).
2. **Een normal** — een richting per vlak, waardoor het vlak glans krijgt in een 3D-programma.
3. **Dubbelzijdig** — hetzelfde vlak ook van de andere kant beschreven, zodat het van beide kanten zichtbaar is.
4. **Een lichaam** — meerdere vlakken samen tot een gesloten vorm (een viervlak/tetraëder).

## Gebruik

Lees de Markdown-bestanden om te zien hoe STL in elkaar zit. Wil je een voorbeeld echt bekijken, kopieer dan een STL-codeblok uit een van de bestanden naar een bestand met de extensie `.stl` en open dat in een 3D-programma of slicer.

## Wat hier (nog) niet te vinden is

- Geen programma dat STL-bestanden maakt of omzet.
- Geen uitleg bij `man.md` over wat de figuur precies voorstelt of waar hij voor dient.
