## **Github?**

**Wat is Github**

klejflkjkl.sdlfkdlkfl;fd

**Commands**

Hieronder zijn voorbeelden van commands die ik gebruikte en heb meegenomen van het vak webapplicaties van het eerste jaar:

     -] $			   prompt
     rm			           command
     -f			           options
     foo.text		           arguments
     ls (map naam)		   list directory (kan je kijken wat er in je map zit)             

     pwd			   print working directory (je ziet waar je zit)
     cd			           change work directory
     touch			   nieuw bestand aanmaken
     mkdir			   make directory (mapje maken)
     ls 			   kijken of alles goed is
     ls -al
     ls -a
     ls -l			   krijg je meer informatie
     rm			           remove
     mv			           move
     cp			           copy
     git clone url		
     git status	
     git -A		           bestanden toevoegen om te comitten
     git commit -m 	           bestanden comitten 
     git push -u origin master

     git reset HEAD^		   commit verwijderen		
     cd ~/.ssh			   kijken of je al ssh key hebt

     cd 			   kom je in je map
     mkdir demo
     :qa!			   eruit
     git remote add origin

**Hoe gebruikte ik Github?**

Toen ik voor het eerst met Github werkte, moest ik een personal acces token nummer aanmaken voordat ik verder kon. Deze code had ik toen niet goed aangemaakt waardoor ik steeds niet verder kon. Na een tijdje had ik de code weer opnieuw aangemaakt met de juiste instellingen en kon toen verder gaan met het uploaden van files naar mijn github.

Na elke aanpassing op mijn werk, push ik het werk naar mijn Github. Dit doe ik met de terminal in Visual Studio Code. Ik werkte eerst in de terminal van mijn Mac, maar al gauw merkte ik dat dit niet fijn werkte, omdat je dan iedere keer weer naar je repository map moest gaan. In de les werd uiteindelijk ook een tip meegegeven om in de terminal van je code editor te werken. Deze tip had ik toen opgevolgd en ik merkte al gauw dat ik het een stuk fijner vond werken. Eenmaal ik de terminal gebruikte ik de volgende commands om mijn bestanden te pushen naar github:

1. Git pull
2. Git status
3. Git add .
4. Git commit -m"..."
5. Git push

In het begin wist ik niet dat je eerst 'git pull' moest invoeren voordat je je werk ging pushen naar je github🙈. Dit zorgde er dan ook voor dat ik een conflict kreeg. Daarnaast had ik eerst ook voor elk vak een ander repository aangemaakt wat ook niet heel handig was😶. Dit heb ik dus uiteindelijk allemaal lopen veranderen naar 1 repository waar al mijn files in stonden voor de drie vakken van PT.

Ook gebruik ik de terminal om mijn ejs pagina's bij te werken. Na elke verandering in mijn code werk ik het weer bij in mijn terminal en refresh ik de localhost:3000 server. De command die ik hiervoor gebruik is

- npm start