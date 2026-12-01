*Tegu on AI kokkuvõttega*

# Peamised punktid

## Tarne ja uued komponendid
- Sheet-komponent valmis Reacti tarnega (Angular veel töös); Reacti versioonile lisandub multisheet (mitme lehe avamine); komponent on ka Figmas.
- Lisandusid icon dropdown ja värvidropdown (Figma tarnekomponentide hulka); näited katavad ikooni ja värvi valimise.
- Dropdown ühendati üheks komponendiks (varem nupp + eraldi dropdown-ala): saab muuta paigutust, nähtavust ja elemente, lisada item'eid ja sektsioone.
- Ligipääsetavus: lisandusid Skip Links (navigatsioonist sisuni hüpe ekraanilugeja kasutajale); vertical stepper sai slot'e toetava variandi (vanades kasutuskohtades võib vaja minna Restore Main Component).
- Angularisse lisandus print-funktsionaalsus (elementide printimisest välja jätmine).

## Parandused ja muutujad
- Horizontal stepperi Selected-oleku värv parandatud (border-muutuja, mitte sinine taust) — veel publitseerimata.
- Secondary nupu olekud (hover/active/focus) kasutavad nüüd tekstivärvi muutujaid; ikooni Figma probleem parandatud — veel publitseerimata.
- Table stripe sai tumedama halli (helehall sulandus taustaga) — veel projektidesse jõudmata.

## Table stripe'i värvi arutelu
- Sinist ei eelistatud (tähistab mujal interaktiivsust / valitud ridu); tumedam hall parandab kontrasti, kuid võib heledal lehel liiga intensiivne olla.
- Kaaluti heledamat override'i või eraldi vahehalli; lõplikku lahendust ei kinnitatud.

## Vormid ja tabelid
- Checkbox card sai small-variandi (32 px); sama suurus tuleb ka filtritele; radio card ja checkbox card jäävad valikute soovitatud lahenduseks — veel tarnimata.
- Tabeliteksti suurus viiakse eraldi muutujasse (projektid saavad üle kirjutada ilma komponenti muutmata; nt 14 ja 16 px).

## Kaardirakenduse Figma
- Figma struktuur korrastatakse (komponendid ja mustrid eraldi, puuduvad disabled-olekud/variatsioonid üle vaadatud, rohkem TEDI-sarnane stiil).
- Dokumentatsioon detailsemaks: lingid, propertid, light/dark info, anatoomia-sektsioonid (child-komponendid ja päritolu); näidismustrid eraldatakse komponentidest.
- Kaardikomponendid paindlikumaks slot'ide abil (osa juba TEDI-Ready teegis); puuduva sisu korral palutakse küsida, mitte eeldada eemaldamist.
- Spinneri tekstivariant on töös (tekst property'na sisse/välja).

## Disainisüsteemi sisend
- Discussion'itesse kogutakse projektide vajadusi (nt floating action bar lehe alumisse nurka); oodatakse märguandeid korduva vajaduse kohta.
- Graafikunäidised koondati Figma Community'sse (horisontaalsed/vertikaalsed tulbad, ühe- ja mitmejoonelised graafikud); Community failid on TEDI projektide kasutajatele redigeeritavad.
- Graafikute arendus jääb tõenäoliselt eraldi teeki (ühist graafikuteeki TEDI-sse ei plaanita); Figma jaoks valmistatakse graafikutükid ja muutujad; arenduses kaalutakse soovituslikku lahendust.

## Kaardikomponentide riskid
- Aluskaardi valiku tekst võib eri taustadel halvasti loetav olla (sõltub pildist/asukohast); MVP tähelepanekud jagada TEDI kaardikomponentide omanikuga.
- Teksti gradient on rakenduses liiga lühike (ei kata kogu tekstitausta); pikem/kõrgem gradient parandaks loetavust.
- Aluskaardi eelvaadet ei saa disainis täielikult kontrollida (tuleb aluskaardi teenusest); rakendus kuvab vastandlikku kaardivaadet eristamiseks.
- Kaardinupule kaalutakse täiendavat varju (esmalt parandada gradient ja MVP lahendus).

## Koosolekute korraldus
- Disaini koosolekute sagedus vaadatakse üle (praegu üle nädala, 15–20 osalejat); kaalutakse kord kuus formaati, seotud tarnetsükliga (tarne iga kuu viimasel neljapäeval → koosolek esimesel esmaspäeval).
- Võimalik kaheosaline rütm (TEDI tarnejagamine + projektide küsimused/sisend); lõplikku sagedust ei otsustatud, tagasiside kogutakse küsitlusega.

# Otsused
- Graafikute arendus jääb tõenäoliselt eraldi teeki — ühist graafikuteeki TEDI-sse ei plaanita (Figmas valmistükid ja muutujad).
- Checkbox card ja radio card (nüüd ka small-variant) jäävad valikute soovitatud lahenduseks.
- Tabeliteksti suurus tuuakse eraldi muutujasse, et projektid saaksid selle ise üle kirjutada.
- (Table stripe'i toon ja koosolekute sagedus jäid lahtiseks.)

## Eelmine koosolek
**TEDI tiim (Kärolin)**
- Avaldada horizontal stepperi värvimuutuja.
- Avaldada secondary button'i parandused.
- Hinnata table striped'i halli tooni.
- Lisada checkbox card'i small-variant.
- Luua tabeliteksti muutuja.
- Korrastada kaardirakenduse Figma struktuur.
- Lisada kaardikomponentidele variatsioonid.
- Lisada spinnerile tekstivariant.
- Koguda floating action bar'i kasutusjuhte.
- Täiendada Figma graafikunäidiseid.
- Teha disaini koosolekute küsitlus.
- Jagada kaardianalüüsi lehe linki.
- Koondada kaardikomponentide probleemid dokumentatsiooni.

**Projektide disainerid**
- Testida sisukorra komponendi scrollimis- ja sticky-lahendusi ning jagada tagasisidet. (eelmisest)
- Anda tagasisidet chat-komponendi katvuse kohta. (eelmisest)
