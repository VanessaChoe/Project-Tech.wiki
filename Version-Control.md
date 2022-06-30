## **Github?**

**Wat is Github**

Github is een hosting platform voor het controle van code (version control) en samenwerking. Github zou je ook nog kunnen beschouwen als portfolio voor een developer. Maar hoe gebruik je Github?

1. Maak een account aan op [https://github.com/](https://github.com/).
2. Maak een repository aan (met de naam van je project bijvoorbeeld).
3. Kies of je een public of private repository en voeg eventueel nog een README file.
3. Open je terminal.
4. Voer in je terminal `cd desktop` --> Zo ga je bijvoorbeeld naar je bureablad.
5. `git clone (jouw github repository url)` --> Er staat nu een mapje met de naam van je repository op je bureaublad.
6. Open je mapje in je code editor en maak vanuit je repository map je bestanden (HTML, CSS, Javascript files etc.).
7. Of sleep de bestanden van je project naar je repository map.

NEXT STEP: push je werk naar je repository!

1. Ga terug naar je terminal en `type git add .` --> Alle gemaakte veranderingen worden nu toegevoegd, benieuwd naar welke bestanden het zijn en kijken of alles klopt?
2. Type: `git status` --> Alle rood gegeven bestanden, hebben veranderingen gekregen.
3. Ziet alles er goed uit? Type `git commit -m" Zet hier een bericht in over bijvoorbeeld je veranderingen in een paar woorden "`
4. Tot slot type `git push` --> Je bestanden zijn nu toegevoegd aan je repository op github!

**Commands**

Hieronder zijn nog een paar voorbeelden van een paar handige commands die ik heb meegenomen van het vak webapplicaties van het eerste jaar:

     ls (map naam)		   list directory (kan je kijken wat er in je map zit)             

     ls 			   kijken of alles goed is
  
     git clone url		
     git status	
     git -A		           bestanden toevoegen om te comitten
     git add a.
     git commit -m "commit message"estanden comitten 
     git push -u origin master

     git reset HEAD^		   commit verwijderen		

     cd 			   kom je in je map

**Hoe gebruikte ik Github?**

Toen ik voor het eerst met Github werkte, moest ik een personal acces token nummer aanmaken voordat ik verder kon. Deze code had ik toen niet goed aangemaakt waardoor ik steeds niet verder kon. Na een tijdje had ik de code weer opnieuw aangemaakt met de juiste instellingen en kon toen verder gaan met het uploaden van files naar mijn github.

Na elke aanpassing op mijn werk, push ik het werk naar mijn Github. Dit doe ik met de terminal in Visual Studio Code. Ik werkte eerst in de terminal van mijn Mac, maar al gauw merkte ik dat dit niet fijn werkte, omdat je dan iedere keer weer naar je repository map moest gaan. In de les werd uiteindelijk ook een tip meegegeven om in de terminal van je code editor te werken. Deze tip had ik toen opgevolgd en ik merkte al gauw dat ik het een stuk fijner vond werken. Eenmaal ik de terminal gebruikte ik de volgende commands om mijn bestanden te pushen naar github:

1. Git status
2. Git add .
3. Git commit -m"..."
4. Git push

In het begin had ik ook voor elk vak een repository aangemaakt wat natuurlijk niet moestte. Dit zorgde er dan ook voor dat ik een conflict kreeg😶. Dit heb ik dus uiteindelijk allemaal lopen veranderen naar 1 repository waar al mijn files in stonden voor de drie vakken van PT.

Ik gebruik dus ook de terminal om mijn ejs pagina's bij te werken. Na elke verandering in mijn code werk ik het weer bij in mijn terminal en refresh ik de localhost:3000 server. De command die ik hiervoor gebruik is

- npm run dev

Bronnen: [https://docs.github.com/en/get-started/quickstart/hello-world](https://docs.github.com/en/get-started/quickstart/hello-world)