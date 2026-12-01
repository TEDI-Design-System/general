*Tegu on AI kokkuvõttega*

# Peamised punktid

## Attachment-komponent
- Laiendatavus vajab varajast lahendust: praegu üks attachment, tulevikus võib vaja minna mitut; lahendus peaks vältima kogu komponendi ümbertegemist (kaalutakse kaardilaadset attachmenti lisainfoga).
- Dokumendiliigi kuvamine vajab täpsustamist: liik määratakse pärast üleslaadimist, hiljem valikud piiratumad; otsustada, kus salvestatud liiki kuvada (attachmenti kirjelduses/küljes vs dokumentide vaates).
- Kasutusmure: placeholder ei näita piisavalt selgelt mille kohta väli käib kui väärtus on valitud ja tühistamine on keeruline (eriti eri dokumendiliikide korral) — label aitaks arusaadavust.
- Projektivajadus üle kontrollida (Kristeli projektis veel ei ilmnenud; RMK projektis võib olla).

## Releasitud komponendid
### Disain
- Detsembri-release 17. detsembril (jõulude tõttu varem); disainikoosolek viiakse release'i järgsesse aega.
- Floating button ja floating pattern said Disabled-oleku; vertical inline edit sai Disabled-oleku ja Icon Only variandi (küljele paigutatav abi-/tagasisidenupp).
- Textareale lisandus valikuline Clear-nupp (vaikimisi väljas); vertical stepperi senine omadus nimetati State'ks ja lisandus fookusstiil (kõik sammud klikatavad).
- Checkbox Card ja Radio Card said Small-variandi; Dropdown Itemilt eemaldati Top/Middle/Last positsioonid (nurgaraadius hallatakse dropdowni tasemel); Dropdown Itemi olek Active → Selected.

#### Disainisüsteemi korrastus
- Figma liigub ühtsema ülesehituse poole: iga komponendi leht sisaldab Default-komponenti, anatoomiat, variatsioone (tabelikujul) ja kasutusnäiteid; lisatud light/dark näited.
- Kaardirakenduse teegid eristatakse selgemalt (komponendid liiguvad teekide vahel; tegelikud komponendid vs mustrid eraldatud; aegunud komponent liigutati TEDI-Ready teeki).
- Muutujate muudatused võivad mõjutada override'e: mõned muutujad jagunesid mitmeks; tiimimuutujate/override'ide kasutajad peavad väärtused üle vaatama; osa uusi muutujaid juba avaldatud.
- Dokumentatsiooni parandatakse kasutajasisendi abil (oodatakse tagasisidet puuduva/raskesti leitava info kohta).

### React ja Angular
- Reactis valmisid inline edit (kompaktne väli, avatav muutmiseks) ja rating (Disabled-olek, ühtlustatud border-värvid).
- Ligipääsetavuseks lisandus Skip Links (klaviatuuriga liikujad saavad külg-/peamenüüst kiiremini edasi); projektides hinnata kasu.
- Angularisse lisandusid Inline Edit, Rating, File Upload, File Drop Zone, CT komponent, Skip Links ja Table Card (File Drop Zone toetab mitme faili lohistamist, võtab rohkem ruumi).

## Järgmisesse release-i tulevad komponendid
### Disain

Navigatsioon:
- Külgmenüüsse tuleb Secondary Side Navigation: kokkupandud peamenüü puhul kuvatakse child item'id eraldi heledas paneelis; kolmetasemelise menüü 3. tase avaneb samas paneelis.
- Parent-linkide käitumine ühtlustati (parent kas mitteklikatav või viib eraldi lehele; eristub tumedama tausta/divider'iga; tagasinupud seotud grupi sulgemisnupuga).
- Menüütekstide kärpimine vajab täpsustamist (praegu kärbib + tooltip; kaaluti wrap'imist või ainult ikooni + tooltip'i; pikad liitsõnad tekitavad liiga palju kolme punkti).
- Navigatsioon on veel disainireview's; oodatakse projektide tagasisidet; kavandatud järgmisse tarnesse koos Angulari DateTimeFieldiga.

Muu: Puuduolevad ZH lehed

### Arendus
- Järgmisesse tarnesse angular: vertical stepper, card stepper, top nav, side nav uuendused, datetime filed, multisheet, filedropzone, fileupload
- Järgmisesse tarnesse react: top nav uuendus, sidenav uuendus, multisheet, filedropzone, fileupload

# Otsused
- Detsembri-release toimub 17. detsembril; disainikoosolek viiakse release'i järele, 1-kord kuus.
