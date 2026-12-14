# WordCraft HU – magyar kiadás

**Nyílt forráskódú szövegszerkesztő, magyar kezelőfelülettel, oktatási és intézményi használatra.**

[Letöltések és kiadások](https://github.com/Andras2/WordCraft-HU/releases) · [Fordítási állapot](https://github.com/Andras2/WordCraft-HU/actions) · [Hibajelentés](https://github.com/Andras2/WordCraft-HU/issues) · [Eredeti projekt](https://github.com/storytold/wordcraft)

> A WordCraft HU az eredeti [WordCraft](https://github.com/storytold/wordcraft) nem hivatalos, önállóan karbantartott magyar kiadása. Nem az ArtCraft csapat hivatalos terjesztése. Az eredeti nyílt forráskódra, dokumentumkezelő motorra és licencekre épül, elsősorban magyar nyelvű oktatási és intézményi Windows–Lubuntu környezethez készült.

**A kiadás alapja:** WordCraft 0.21.0. A magyar kiadások azonosítója a `hu-v*` Git-címke. Az alkalmazásban látható eredeti programverzió ettől eltérhet. A ténylegesen elérhető telepítők a Releases oldalon találhatók.

## Tartalom

- [A program bemutatása](#a-program-bemutatása)
- [A magyar kiadás újdonságai](#a-magyar-kiadás-újdonságai)
- [Funkciók és fájlformátumok](#funkciók-és-fájlformátumok)
- [Letöltés és telepítés](#letöltés-és-telepítés)
- [Frissítés és intézményi telepítés](#frissítés-és-intézményi-telepítés)
- [Fejlesztőknek és karbantartóknak](#fejlesztőknek-és-karbantartóknak)
- [Fejlesztési állapot és korlátok](#fejlesztési-állapot-és-korlátok)
- [A magyar irodai csomag](#a-magyar-irodai-csomag)
- [Licenc és közreműködők](#licenc-és-közreműködők)

## A program bemutatása

A WordCraft az ArtCraft csapat modern, Rust nyelven fejlesztett szövegszerkesztője. A jól ismert menüszalag, stílusok, táblázatok, változáskövetés, hivatkozások és körlevelek a megszokott irodai munkafolyamatokat támogatják. A program DOCX-fájlokat nyit meg és ment, így Microsoft Wordben készült dokumentumokkal is használható, a kompatibilitás jelenlegi korlátain belül.

A natív [egui](https://github.com/emilk/egui) felület nem igényel Electron vagy Tauri környezetet. A dokumentumok szerkesztése helyben történik, internetkapcsolat nélkül is. Az eredeti projekt Windows, macOS, Linux, BSD és WebAssembly platformokat céloz; a magyar kiadási rendszer jelenleg Windows x64 és Linux amd64 csomagokat készít.

![A WordCraft menüszalagja és dokumentumnézete](docs/images/hero.png)

*A beépített mintadokumentum, a stílusgyűjtemény, a vonalzók és a Navigáció ablak.*

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/review.png" alt="Véleményezés és változáskövetés" width="100%"><p align="center"><sub><b>Véleményezés:</b> megjegyzések, változások követése, elfogadás és elutasítás.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/references.png" alt="Hivatkozások és tartalomjegyzék" width="100%"><p align="center"><sub><b>Hivatkozások:</b> tartalomjegyzék, lábjegyzetek, idézetek és képaláírások.</sub></p></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/design.png" alt="Dokumentumtervezés" width="100%"><p align="center"><sub><b>Tervezés:</b> témák, stíluskészletek, vízjelek és oldalszegélyek.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/dark.png" alt="Sötét mód és formázási jelek" width="100%"><p align="center"><sub><b>Sötét mód:</b> beszúrási eszközök és formázási jelek megjelenítése.</sub></p></td>
</tr>
<tr><td colspan="2"><img src="docs/images/layout.png" alt="Oldalelrendezés és szöveg körbefuttatása" width="100%"><p align="center"><sub><b>Elrendezés:</b> iniciálék, szöveg körbefuttatása, elválasztás és sorszámozás.</sub></p></td></tr>
<tr><td colspan="2"><img src="docs/images/backstage.png" alt="Fájl menü és sablonok" width="100%"><p align="center"><sub><b>Fájl:</b> sablonok, legutóbbi dokumentumok, tulajdonságok és exportálás.</sub></p></td></tr>
</table>

*A képernyőképek az eredeti projekt dokumentációjából származnak; nem a magyar kiadás tesztképei.*

## A magyar kiadás újdonságai

- A központi magyar fordítások megőrzése, a hiányzó fordítási kulcsok és az angolul maradt feliratok kiegészítése.
- A v0.1 magyarítási javítócsomag 477 új egyedi fordítási kulcsot ad hozzá; a közös, 1277 soros magyar katalógus változatlan maradt.
- A magyar Microsoft Wordben megszokott szakkifejezések követése, ahol az eredeti funkció megfelel ezeknek.
- A körlevél, nyomtatás, dokumentum-helyreállítás, képformázás, táblázatok, mezők, makrók és nyelvi beállítások magyar feliratainak bővítése.
- Automatikus nyelvválasztás esetén magyar felület a HU buildben. Másik nyelv továbbra is választható a beállításokban; a korábban mentett nyelvválasztás megmaradhat.
- Rögzített központi nyelvi és betűkészlet-függőségek a kiadási fordítás során.
- Saját GitHub Releases kiadások, az eredeti önfrissítő helyett.

A magyar katalógus a `crates/ui-egui/i18n-hu/` könyvtárban található. A magyarítás nem változtatja meg a DOCX dokumentumkezelő motort. A kezelőfelület nyelve és a dokumentum helyesírási nyelve külön beállítás.

A magyar dokumentumnyelv, a Times New Roman és az A4 nem lett külön kötelező alapértékként beállítva ebben a magyarításban. Az eredeti alkalmazás új dokumentumokra vonatkozó beállításai és a meglévő dokumentumok formázása megmaradnak.

## Funkciók és fájlformátumok

Az alábbiak az eredeti alkalmazás dokumentált képességei. A magyarítás nem jelenti azt, hogy minden funkciót külön megvalósítottunk vagy teljes körűen teszteltünk.

| Terület | Funkciók |
|---|---|
| Szövegírás | Automatikus javítás, intelligens idézőjelek, listák automatikus formázása, kijelölés, vágólap, visszavonás, keresés és csere, reguláris kifejezések |
| Betűformázás | Betűtípus, betűméret, félkövér, dőlt, aláhúzott és áthúzott szöveg, alsó és felső index, kiemelés, színek, formátummásoló |
| Bekezdések | Igazítás, behúzás, térköz, sorköz, tabulátorok, szegély és árnyékolás, együtt tartás, fattyú- és árvasorok kezelése |
| Stílusok | Beépített és egyéni stílusok, élő előnézet, stíluskészletek, témák |
| Listák | Felsorolás, számozás, többszintű lista, egyéni számozási formátumok |
| Táblázatok | Beszúrás, cellaegyesítés és -felosztás, táblázatstílusok, ismétlődő fejléc, rendezés, képletek, szöveg és táblázat közötti átalakítás |
| Oldalelrendezés | Margók, tájolás, papírméret, hasábok, oldal- és szakasztörések, élőfej és élőláb, oldalszám, vízjel, iniciálé, elválasztás |
| Objektumok | Képek átméretezése, vágása, szín- és fényerőkorrekciója, háttér eltávolítása, alakzatok, szövegdobozok, szöveg körbefuttatása |
| Hivatkozások | Tartalomjegyzék, lábjegyzet, végjegyzet, idézetek és irodalomjegyzék (APA, MLA, Chicago, IEEE), ábrajegyzék, tárgymutató, kereszthivatkozás |
| Véleményezés | Helyesírás- és nyelvhelyesség-ellenőrzés a támogatott nyelvekhez, szószámlálás, megjegyzések, változáskövetés, összehasonlítás, szerkesztés korlátozása, akadálymentességi ellenőrzés |
| Levelezés | Körlevél CSV-adatforrásból, egyesítési mezők, címblokk, megszólítás, szabályok, előnézet, borítékok és címkék |
| Nézet | Nyomtatási és webes elrendezés, vázlat, olvasási és fókuszmód, nagyítás, navigáció, vonalzók, rácsvonalak, sötét mód |

### Fájlformátumok

| Formátum | Művelet |
|---|---|
| DOCX (Office Open XML) | Megnyitás és mentés |
| DOC (Word 97–2003) | Importálás, nem visszamentés az eredeti formátumba |
| ODT, RTF, HTML, Markdown, LaTeX, TXT | Importálás és exportálás |
| PDF | Exportálás kijelölhető szöveggel, hivatkozásokkal és könyvjelzőkkel |
| PNG | Dokumentumoldalak képként történő exportálása |

Összetett Microsoft Word-dokumentumoknál a tördelés, a beágyazott objektumok és az eredeti formázás megőrzése külön ellenőrzést igényel. Fontos dokumentumok szerkesztését mindig másolaton kezdjük.

## Letöltés és telepítés

A magyar telepítőket a [WordCraft HU Releases](https://github.com/Andras2/WordCraft-HU/releases) oldalról töltsük le. Privát tároló esetén GitHub-bejelentkezés és hozzáférési jogosultság szükséges. Az előzetes kiadások nem feltétlenül kapnak Latest jelölést.

| Rendszer | Formátum | Használat |
|---|---|---|
| Windows x64 | `.msi` | Telepítőcsomag |
| Windows x64 | `.zip` | Kicsomagolható, hordozható változat |
| Linux amd64 (x86_64) | `.deb` | Natív Debian/Ubuntu/Lubuntu telepítés |
| Linux amd64 (x86_64) | `.tar.gz` | Kicsomagolható Linux-változat |

A magyar csomagok `hu-` előtaggal jelennek meg a sikeres fordítás után. A Windows MSI nincs digitálisan aláírva; ezért a Windows biztonsági figyelmeztetést jeleníthet meg. A telepítés előtt ellenőrizzük a letöltés forrását és ellenőrzőösszegét.

### Windows

Töltsük le az MSI-t, majd indítsuk el a telepítőt. Intézményi gépen a rendszergazda válassza a minden felhasználóra vonatkozó telepítést, ha az szükséges. A hordozható ZIP teljes tartalmát külön könyvtárba csomagoljuk ki, majd indítsuk a `wordcraft.exe` fájlt.

Ha a program grafikus illesztőprogram miatt nem indul, az eredeti projekt dokumentációja a Vulkan háttérrendszer kipróbálását is javasolja. PowerShellben, a futtatható állomány mappájában:

```powershell
$env:WGPU_BACKEND = 'vulkan'
& .\wordcraft.exe
Remove-Item Env:WGPU_BACKEND
```

Ez hibaelhárítási lehetőség, nem kötelező beállítás.

### Lubuntu, Ubuntu, Debian

A letöltött DEB-fájlt az IT rendszergazda telepíti a letöltés könyvtárából:

```bash
sudo apt install ./LETOLTOTT_CSOMAG.deb
```

A helyőrző helyére a tényleges fájlnév kerül. A natív csomag rendszerszintű, így a tanári profilból is elindítható. A tanári fióknak nem szükséges terminál- vagy telepítési jogosultságot biztosítani.

### Magyar helyesírás és betűkészletek

A helyesírás és elválasztás a WordCraft eredeti nyelvi motorjára épül. A központi nyelvi adatok jegyzékében a magyar nyelvhez is szerepelnek erőforrások, de a magyar helyesírás, elválasztás és nyelvhelyesség tényleges működését külön kell tesztelni. A dokumentum ellenőrzési nyelvét magyarra kell állítani, ahol erre szükség van.

Debian/Ubuntu alatt a magyar Hunspell-szótár telepíthető:

```bash
sudo apt install hunspell-hu
```

A szótárak telepítésével kapcsolatos eredeti útmutató: [Helyesírási szótárak](docs/spelling-dictionaries.md).

A Times New Roman használatához a betűtípusnak rendelkezésre kell állnia a célgépen. Ubuntu/Lubuntu alatt, ha a csomag elérhető és a licencfeltételek elfogadhatók:

```bash
sudo apt install ttf-mscorefonts-installer
```

A betűtípus telepítése önmagában nem változtatja meg a WordCraft alapértelmezett dokumentumstílusát.

### Ellenőrzőösszegek

A kiadási fájlokhoz platformonként SHA256 ellenőrzőösszeg tartozik. A letöltött fájl ellenőrzése Linuxon:

```bash
sha256sum LETOLTOTT_CSOMAG.deb
```

Windows PowerShellben:

```powershell
Get-FileHash .\LETOLTOTT_CSOMAG.msi -Algorithm SHA256
```

A kapott értéket hasonlítsuk össze a Releases oldalon mellékelt megfelelő `SHA256SUMS-*.txt` fájlban szereplő értékkel.

## Frissítés és intézményi telepítés

- A magyar kiadást a saját GitHub Releases oldaláról frissítsük; a hivatalos önfrissítő a HU buildben ki van kapcsolva.
- Az eredeti és a magyar natív csomag belső telepítési azonosítói megegyeznek. Ne telepítsük őket egymás mellé.
- Linuxon minden érintett felhasználói profilban ellenőrizzük a korábban telepített eredeti Flatpak-változatokat. Azonos alkalmazásazonosítójuk miatt a régi Flatpak indítóikon elfedheti a magyar DEB indítóját.
- Ha a hivatalos ArtCraft Launcher vagy csomagtároló továbbra is telepítve van, ügyeljünk arra, hogy ne cserélje le a magyar kiadást.
- A rendszergazda telepítse a csomagot; a korlátozott felhasználói fiókok csak futtassák az alkalmazást.
- Eltávolítás vagy frissítés előtt mentsük a felhasználói dokumentumokat, sablonokat és szótárakat.

A felhasználói Flatpakok ellenőrzése az IT fiókból (a `Tanar` helyére az adott fiók pontos neve kerül):

```bash
sudo -H -u Tanar flatpak list --user --app
```

Ha a listában az eredeti WordCraft szerepel, a felhasználó kijelentkezése után célzottan eltávolítható:

```bash
sudo -H -u Tanar flatpak uninstall --user ai.storyteller.wordcraft
```

## Fejlesztőknek és karbantartóknak

A magyar fordítások forrása a beépített magyar katalógus és az eredeti [craft-i18n](https://github.com/storytold/craft-i18n) projekt. A kiadási rendszer a rögzített [craft-fonts](https://github.com/storytold/craft-fonts) függőséget is használja.

A `.github/workflows/hu-build.yml` munkafolyamat `hu-v*` címkék feltöltésekor Windows x64 és Linux amd64 csomagokat készít, majd a sikeres platformcsomagokat publikálja. A build időkorlátja platformonként 240 perc. A saját kiadási munkafolyamat nem futtatja a teljes Rust regressziós tesztcsomagot; a csomagolási ellenőrzések megmaradnak. A korábbi hivatalos munkafolyamatok archiválva vannak.

Az eredeti projekt Rust-rétegei közé tartozik a dokumentummodell, a betűkészlet- és helyesírási motor, a tördelés, a DOCX és egyéb formátumok kezelése, a megjelenítés, a PDF-export, a parancsmotor és az egui felület. Az alkalmazás parancssori eszközzel és MCP-felülettel is rendelkezik. Az automatizálási hozzáférést csak megfelelően korlátozott olvasási és írási könyvtárakkal használjuk.

Részletes eredeti fejlesztői dokumentáció: [MCP](docs/mcp.md) · [Vezérlési protokoll](docs/control-protocol.md) · [Közreműködési útmutató](AGENTS.md) · [Eredeti README (angolul)](https://github.com/storytold/wordcraft/blob/main/README.md).

### Hibajelentés

Hiba esetén adjuk meg a HU kiadás címkéjét, az operációs rendszert, a telepítési módot és a reprodukálás lépéseit. Az eredeti alkalmazás naplózási helyei:

- Linux: `~/.config/wordcraft/logs/wordcraft.log` (alapértelmezésben).
- Windows: `%APPDATA%\WordCraft\logs\wordcraft.log`.

A napló vagy dokumentum megosztása előtt távolítsuk el a személyes és intézményi bizalmas adatokat.

## Fejlesztési állapot és korlátok

Az eredeti WordCraft alfa állapotú alkalmazás. A magyar kiadás nem tekinthető teljes értékű, minden funkcióban azonos Microsoft Word-helyettesítőnek. Az eredeti fejlesztési terv külön említi a DOCX-fájlok megőrzési hűségét, az összetett diagramokat és SmartArt-objektumokat, az oldaltördelést, a stabilitást és a natív nyomtatást mint további fejlesztési területeket.

A magyarítás statikus ellenőrzése nem helyettesíti a futásidejű tesztelést. Intézményi bevezetés előtt ellenőrizzük a valódi tananyagok, körlevelek, táblázatos dokumentumok, fejlécek, nyomtatás és PDF-export működését, valamint a memóriahasználatot a célgépeken.

További információ: [Fejlesztési ütemterv](ROADMAP.md) · [Ismert hiányosságok](docs/gaps.md) · [Funkciólista](docs/parity-checklist.md) · [Kompatibilitási értékelés](docs/target-app-parity.md).

## A magyar irodai csomag

| Alkalmazás | Feladat | Letöltés |
|---|---|---|
| [WordCraft HU](https://github.com/Andras2/WordCraft-HU) | Szövegszerkesztés | [Kiadások](https://github.com/Andras2/WordCraft-HU/releases) |
| [GridCraft HU](https://github.com/Andras2/GridCraft-HU) | Táblázatkezelés | [Kiadások](https://github.com/Andras2/GridCraft-HU/releases) |
| [DeckCraft HU](https://github.com/Andras2/DeckCraft-HU) | Bemutatókészítés | [Kiadások](https://github.com/Andras2/DeckCraft-HU/releases) |
| [PDFCraft HU](https://github.com/Andras2/PdfCraft-HU) | PDF-olvasás és -szerkesztés | [Kiadások](https://github.com/Andras2/PdfCraft-HU/releases) |

Az eredeti ArtCraft közösség és alkalmazások: [getartcraft.com](https://getartcraft.com/) · [Alkalmazások](https://getartcraft.com/apps) · [Discord](https://discord.gg/artcraft).

## Licenc és közreműködők

A WordCraft az eredeti projekt szerint választhatóan [MIT](LICENSE-MIT) vagy [Apache-2.0](LICENSE-APACHE) licenc alatt érhető el.

Copyright (c) 2026 ArtCraft Team és a WordCraft közreműködői. A kötelező jogi tájékoztatások a [NOTICE](NOTICE) fájlban, a betűkészletek, ikonok, képek és egyéb erőforrások szerzői, forrásai és licencei az [ATTRIBUTION.md](ATTRIBUTION.md) fájlban találhatók.

A magyar fordítások a craft-i18n közreműködőinek munkájára épülnek. A magyar katalógushoz tartozó [jóváírások](crates/ui-egui/i18n-hu/ATTRIBUTION.md) és [MIT](crates/ui-egui/i18n-hu/LICENSE-MIT), illetve [Apache-2.0](crates/ui-egui/i18n-hu/LICENSE-APACHE) licencek megmaradnak.

Az ArtCraft márkanév és logók az eredeti ArtCraft csapat védjegyei, nem részei a forráskód szabad licencének. A márkaelemek használatára külön [feltételek](docs/brand/LICENSE-brand.txt) vonatkoznak. Ez a README nem használ hivatalos ArtCraft-logót, és nem állít hivatalos támogatást vagy jóváhagyást.

Köszönet az eredeti fejlesztőknek, fordítóknak és a nyílt forráskódú közösségnek.
