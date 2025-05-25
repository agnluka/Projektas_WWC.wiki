### Sveiki atvykę į žaidimo Wild West Cepelinai wiki!
### Komandos WWC nariai
***
Žaidimo autorės Kauno technologijos universiteto, Multimedijos technologijos, IFZ-3/2 grupės studentės:
* Rugilė Vizbaraitė - programavimas, iliustracijos.
* Neringa Kriščiūnaitė - animacijos ir iliustracijos.
* Gerda Mingailaitė - programavimas, iliustracijos.
* Agnė Lukavičiūtė - programavimas, projekto vadovė.

### Projekto aprašymas
***
„Wild West Cepelinai“ – tai 2D šaudymo žaidimas, skirtas vienam arba dviems žaidėjams. Žaidžiant dviese, žaidimas vyksta lokaliu režimu tame pačiame kompiuteryje: vienas žaidėjas valdo savo veikėją naudodamas WASD klavišus, o kitas – rodyklių klavišus.
Pasirinkus vieno žaidėjo režimą, žaidėjas varžosi su dirbtinio intelekto (AI) valdomu priešu. Žaidimo tikslas – laimėti, nušauti preišininką.

Prieš pradedant žaidimą, žaidėjai gali pasirinkti savo veikėjo aprangą. Taip pat galima pasirinkti norimą temą – lygį, kuriame vyksta žaidimas. Kiekvienas lygis pasižymi skirtinga aplinka, ginklais ir kulkų tipais.

### Techninis aprašymas
***
Žaidimas „Wild West Cepelinai“ buvo sukurtas pasinaudojant „Unity“ žaidimų kūrimo varikliu. Pagrindinis komandos susisiekimas vyko „Discord“ platformoje, taip pat buvo naudotasi „Messenger“ platforma. Komandos darbo pasiskirstymui ir eigai dokumentuoti buvo pasinaudota „Jira“ platforma.

Pagrindinis techninis reikalavimas - sukurti 2D žaidimą, kuriame du žaidėjai galėtų šaudyti vienas į kitą. Pagrindinės įvykdytos užduotys:
Sukurti žaidimo aplinką.
Sukurti pirmą veikėją.
Sukurti antrą veikėją.
Sukurti žaidėjų gyvybių skaičiuoklę.
Sukurti priešą ir jo funkcijas.
Padaryti kiekviename lygyje taškų skaičiuoklę.
Ir t.t. 
Pilnas užduočių sąrašas pateiktas [šiame puslapyje](https://github.com/agnluka/Projektas_WWC/wiki/Backlog).

### Architektūra
***
Tik paleidus žaidimą pirmas atvaizduojamas objektas yra pagrindinio meniu scena ir klasė, kuri saugo mygtukų funkcijų metodus. Šie mygtukai veikia, kaip jungtys į kitas scenas, pavyzdžiui, nustatymai, aprangos meniu arba išėjimas iš žaidimo. Paspaudus mygtuką nustatymai (options) yra užkraunama nustatymų scena, kurioje yra valdomi žaidimo efektų ir muzikos garso lygiai. Grįžus į pagrindinį meniu galima paspausti mygtukus atsakingus už žaidimo režimo pasirinkimą ir nuvedimą į aprangos pasirinkimo (customization) meniu sceną. Šioje scenoje esanti klasė, saugo aprangos bei žaidėjo spalvos pasirinkimus, kurie vėliau matomi žaidžiant lygiuose. Iš aprangos scenos pereinama į lygių pasirinkimo (level select) meniu klasėje, kurioje yra aprašomas trijų lygių mygtukų funkcionalumas. Paspaudus ant norimo lygio (mygtuko), pereinama į lygio sceną, kurioje iš karto paleidžiamas atgalinio skaičiavimo metodas ir žaidėjo kontrolių lentelė. Po trijų sekundžių metodas ir objektas yra išjungiami ir paleidžiami laikmačio bei žaidėjų judėjimo ir šaudymo metodai. Jeigu žaidėjai nušauną vienas kitą dar nepasibaigus laikmačiui arba laikmatis pasibaigia lygis sustabdomas ir atidaromas žaidimo pabaigos (game over) langas. Šiame lange esanti klasė yra atsakinga už žaidimo grįžimą į pagrindinį meniu, lygio perkrovimą, išėjimą iš žaidimo ir svarbiausiai parodoma, kuris žaidėjas nugalėjo ir kiek taškų surinko.

### Testavimas
***
<html>

<body lang=PL style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


Nr. | Veiksmas | Hipotezė | Rezultatas
-- | -- | -- | --
1 | Spaudžiamas „1 player mode” arba „2 player   mode” mygtukas | Pereinama į aprengimo meniu | Hipotezė pasitvirtino
2 | Spaudžiamas „Levels” mygtukas aprengimo   meniu | Pereinama į lygių pasirinkimo meniu | Hipotezė pasitvirtino
3 | Spaudžiamas pasirinktas lygis („Cepelinai”,   „Gravitacija”, „Platformos”) | Pereinama į patį žaidimą, užkrautas   fonas yra pagal pasirinktą lygį | Hipotezė pasitvirtino
4 | Spaudžiami mygtukai „W“, „A“, „S“, „D“   arba rodyklytės, jei dviejų žaidėjų režimas | Atitinkami žaidėjai pajuda | Hipotezė pasitvirtino
5 | Vieno žaidėjo režimas yra pasirinktas | Priešas juda ties žaidėjo ir jį šaudo | Hipotezė pasitvirtino
6 | Žaidėjas nušauna kitą žaidėją arba   prieša | Žaidimas baigiasi, rodomas laimėtojo   vardas | Hipotezė pasitvirtino



<!--EndFragment-->
</body>

</html>


### Vartotojo dokumentacija
***
Atidarius žaidimą matome pagrindinį meniu, kuriame yra 4 mygtukai: 1 player - vieno žaidėjo režimas, 2 players - dviejų žaidėjų režimas, options ir quit.
![image](https://github.com/user-attachments/assets/2cd48a93-a7a8-4de8-84c3-16d6815ec1bd)

Options lange galima pasirinkti foninio garso stiprumą ir garso efektų stiprumą.
![image](https://github.com/user-attachments/assets/e3a01820-d0e8-4049-b13c-8d53c59930fd)

Norint pradėti žaidimą reikia pasirinkti vieną iš player mygtuku: 1 player arba 2 players.

Pasirinkus 1 player režimą, vartotojas valdys tik vieną veikėją ir rungsis prieš kompiuteriu valdomą veikėją. Pasirinkus 2 players režimą, žaidimą turės valdyti du vartotojai ir rungsis vienas prieš kitą.

Pasirinkus norimą režimą, vartotojas perkeliamas į aprangos pasirinkimo langą. Jame vartotojas gali parinkti žaidėjų aprangas - kepurė ir rūbai, ir gali pasirinkti vieną iš siūlomų veikėjo spalvų.
![image](https://github.com/user-attachments/assets/a173d97d-ccf3-4f1f-900b-ee7f5ebff9d9)


Pasirinkus veikėjo aprangą toliau vartotojas perkeliamas į lygių pasirinkimo langą, kurime gali pasirinkti vieną iš trijų lygių: “Gedimino pilis”, “Gravitacija” ir “Platformos”.
![image](https://github.com/user-attachments/assets/284555d6-cc71-4bba-8e01-3db7ab4c4045)


Pasirinkus vieną iš lygių, kiekvieno žaidimo pradžioje pasirodo mygtukų instrukcijos, kurios rodomos ekrane 3 sekundes, kol žaidimas pradedamas

Lygis “Gedimino pilis”:
![image](https://github.com/user-attachments/assets/32e7040e-3f8f-4c89-bc3d-341e6c66d5c4)

Vartotojas atsiras lygyje, kurio iliustracijos turi lietuvišką tematiką - fone matosi vilniaus Gedimino bokštas, danguje vietoj debesų skraido cepelinai, o šio lygio šaudomasis ginklas yra cepelinų bazūka. Lygyje žaidėjas šaudo cepelinų šoviniais.

Lygis “Gravitacija”:
![image](https://github.com/user-attachments/assets/7b2bc935-3984-407c-8678-53c6c9dbaf97)

Vartotojas atsiras lygyje, kurio iliustracijos turi kosmoso tematiką. Šiame lygyje vartotojai juda ant mėnulio ir šaudo pistoletais. Ypatinga šio lygio funkcija, kad pašokus į viršų jaučiasi gravitacijos nebuvimas, t.y. pašokimas į viršų būna daug aukštesnis.

Lygis “Platformos”:
![image](https://github.com/user-attachments/assets/42b7fb40-9e65-4935-82b5-251554e2ddef)


Vartotojas atsiras lygyje, kuris turi kosmoso tematikos iliustracijas, tačiau šiame lygyje atsirnda papildomos funkcijos - judančios platformos, ant kurių galima užšokti ir nuo jų nušokti. Taip padidėja žaidimo sudėtingumas. Šiame lygyje vartotojai šaudo šaunamuoju ginklu “lazeris”.

Pasibaigus žaidimo laikui arba laimėjus vienam iš žaidėjų atsiranda “game over” langas ir galimybės arba vėl pradėti žaidimą tame pačiame lygyje arba grįžti į pagrindinė meniu. Pasirinkus grįžti į menių galima arba išvis palikti žaidimą, arba pradėti visą žaidimą nuo pradžių. 

Kiekviename lygyje taip pat yra gyvybių juosta, kuri parodo kiek gyvybių liko kiekvienam žaidėjui ir dešiniajame viršutiniame kampe - options mygtukas, kuris bet kurio metu leidžia sustabdyti, išjungti arba iš naujo pradėti žaidimą.

Žaidimo veikėjas:

Juda WASD arba rodyklinių mygtukų pagalbą;
Gali šaudyti ctrl arba E mygtukais;
Gali pasirinkti norimą spalvą ir aprangą. (Atkreipkite dėmesį, kad išvaizdos pasirinkimą reikia atlikti prieš pradedant žaidimą, išvaizdos pasirinkimo lange.)

### Žaidimo taisyklės
***
Veikėjas arenoje gali judėti pirmyn, atgal, pašokti ir “Platformos”  lygyje nusileisti žemyn.
Veikėjas turi nustatytą gyvybių skaičių (HP) rodomą gyvybių juostoje. Jei išnaudojamos visos gyvybės veikėjas miršta ir atsiranda “game over” langas.
Visi ginklai daro vienodą žalą veikėjui, nepaisant kuriame lygyje žaidžiama.
Vienas žaidimas trunka 60s, nespėjus nugalėti priešininko per tą laiką žaidimas baigiamas ir atsiranda “game over” langas.
Žaidimą galima žaisti kiek norima kartų, bet kuriame lygyje.
