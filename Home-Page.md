# Svetainė projekto IF-6/1
Čia bus rašoma svarbiausia informacija.

# Užregistruota komanda LAMA GitHub aplinkoje:
Linas
Aldas
Marius
Andrius

# Idėjos aprašas (užduoties analizė)
Pagrindinė tinklapio paskirtis – padėti vartotojui susirasti žaidimo partnerį arba prisijungti prie kitų organizuojamų žaidimų ir palengvinti turnyrų organizavimą. Sistema sudaryta iš duomenų bazės (kurioje bus talpinama visa informacija) ir internetinio puslapio. Duomenų bazė ir puslapis apjungiami į visumą.

Vartotojas puslapio meniu juostoje galės matyti šias skiltis:
* „Noriu, bet neturiu su kuo“ – kurioje vartotojas galės sukurti žaidėju paieškos užklausą, arba pats prisijungti prie kitų vartotojų sukurtų užklausų.
* „Turnyrai“ – šioje skiltyje vartotojas galės matyti visus organizuojamus turnyrus ir prie jų prisijungti.
* „Skelbimai“ – skelbimų skiltyje vartotojas galės matyti kitus skelbimus, bei skelbti naujus.
* „Login ir Password“ – vartotojas galės prisiregistruoti ir prisijungti prie sistemos.

Taip pat pasidomėjome kitu tinklapiu, kuris gali atlikti panašias funkcijas – „Facebook“. Mūsų tinklapis nuo „Facebook“ išsiskiria tuo, kad jis ne tik palengvina draugų (žaidėjų) paiešką ir bendravimą (nereikia ieškoti draugų (žaidėjų) tarp daugybės grupių „Facebook“: viskas bus vienoje skiltyje), bet ir suteikia naujų galimybių, tokių kaip patogus turnyrų organizavimas.

# Reikalavimai projektruojamai sistemai
Funkciniai:
1. Vartotojas galės ieškoti žaidimų partnerių pagal veiklą, vardą, laiką, vietą, trūkstamų žmonių skaičių, kontaktus (telefonas, „Messenger“ ir t.t.).
2. Vartotojas galės peržiūrėti informaciją apie žaidimų turnyrus: datą, laiką, rezultatus, prizus.
3. Vartotojas turės galimybę peržiūrėti ir kurti skelbimus: renginiai ir konkursai, reklamos, pavežimas iš vieno miesto į kitą, pirkimai / pardavimai.

Nefunkciniai:
1. Grafinė sąsaja turi būti suprantama ir aiški pradedančiajam vartotojui.
2. Tinklapyje naudojama lietuvių kalba.
3. Tinklapis turi būti suderinamas su „Windows“ operacine sistema („Windows 7“ ir aukščiau).

# Projekto valdymo įrankio pasirinkimas
Šiuo metu egzistuoja daug įrankių skirtų projektų valdymui. Šio projekto metu išsikeliame šiuos reikalavimus projektų valdymo sistemai:
1. Projekto failu turi būti paprasta pasidalinti su komandos nariais.
2. Komandos nariai turi gebėti pridėti užduotis nuotoliniu būdu.
3. Turi būti nemokama.

Funkcijas įgyvendiname naudojant Visual Studio 2017, kadangi produktas yra aprūpinamas KTU universiteto. Renkantis projekto valdymo sistemą nagrinėjome šiuos įrankius: „ASP.NET,“ „Nancy,“ „ServiceStack“ ir pasirinkome  „ServiceStack,“ kadangi tai buvo patogiausia sistema testuojant sukurtas funkcijas. Tinklalapio sąsają kuriame HTML5 ir css3 stiliumi.

# Testavimo planas
Norėdami įsitikinti ar programinė įranga atitinka konkrečius jai keliamus reikalavimus, ar atitinka savo paskirtį, turime testuoti sistemą. Programinės įrangos testavimas apima priemones, skirtas programinės įrangos kokybei įvertinti ir užtikrinti bei leidžia išsiaiškinti programinės įrangos defektus. Kiekvienam testui yra sukuriama standartinė sistemos pradinė situacija, paduodami įvairūs duomenys. Gauti rezultatai tikrinami su tikėtinais ir taip stebime, ar mūsų sistema veikia korektiškai.
![Registracija/Prisijungimas](https://lh3.googleusercontent.com/dPpZDqw1Sbvp72nax1Irple2rjVjHI3aBbFqXo4MKuXRxjceLxyKlYDh05ng_eCKv3DZMTjLCQZ2qDxy6clFOqhBfh5bTC3x3SUNs_QpMx4ulXs1BjjewoaQvZ9M5eCsdQk4ngIhimkCZ2nCHi8nQJglTUpQFHdgJ5QBKsMulXbdNgXT4WpjadkvUYF-4AdoObO440x4dPLpsU0Iyp__Lil3BwNu-jk9d5rpDtZ19qerPZuVmT9xNWVtt-zuIZBwhZkorGSr3AMvEwyYxpmMNNviQ5W_6nzvdx9mGH_9Y2sAj4Giy4bGSvquOW0hdOWzKnIyayvxkRAza3axBnJKQ4ziHTr676x4L8a8p9g10VhAZsY9GxZxHKOD2dObs3yu5-9tMJrZW-ASvobWYudXuFKo_5FratyPnswViTOITdVZJIsIcRCqaa0ylUHEsPhhq-jDWPMorlcN5QmeydOuaVXExR0IuJeasRuMCVskbZKp7IniF9tQNzXdVbE83ednV0R3P4pnLdbJc6pAEhfTXXBgFA_EePCzJkiXtKEH86keBUF61qPSy0qfiGxpnVrhlxi8t_SkrqecH7r7McPpGXjZP1rfFrpqrYvMKeLPU2Cv2m-YzoLkoNSQ2zZZEHFe6KQAIyBS_we5ozyx8OMlQ7-djrW6r6Tq=w649-h273-no)
Tekstas