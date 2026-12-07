<!DOCTYPE html>
<html lang="de"><head><meta charset="utf-8"><title>GeoGuessr Städte-Trainer</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f3f6f1;--cd:#fff;--tx:#1b261d;--mu:#6a786c;--ac:#2f7d4f;--bad:#c0392b;--bd:#d8dfd5;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#131a14;--cd:#1c251e;--tx:#e6efe7;--mu:#93a395;--ac:#4cb877;--bad:#e5675a;--bd:#2c382f}}
:root[data-theme="dark"]{--bg:#131a14;--cd:#1c251e;--tx:#e6efe7;--mu:#93a395;--ac:#4cb877;--bad:#e5675a;--bd:#2c382f}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.4 system-ui,-apple-system,"Segoe UI",sans-serif;min-height:100vh;display:flex;justify-content:center}
main{width:100%;max-width:560px;padding:20px 16px}
h1{font-size:1.5rem;margin:8px 0 4px}
.card{background:var(--cd);border:1px solid var(--bd);border-radius:14px;padding:18px;margin-top:14px}
.mu{color:var(--mu)}
button{font:inherit;border:1px solid var(--bd);background:var(--cd);color:var(--tx);border-radius:10px;padding:11px 16px;cursor:pointer}
button.p{background:var(--ac);border-color:var(--ac);color:#fff;font-weight:600}
.big{display:block;width:100%;margin-top:10px;padding:16px;text-align:left}
.row{display:flex;gap:8px;margin-top:14px}
input{flex:1;min-width:0;font:inherit;padding:12px;border-radius:10px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)}
input:focus{outline:2px solid var(--ac)}
.land{font-size:1.7rem;font-weight:700;margin:6px 0}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:12px;min-height:34px}
.chip{background:color-mix(in srgb,var(--ac) 18%,transparent);border-radius:99px;padding:3px 11px;font-size:.9rem}
.msg{min-height:1.4em;margin-top:10px;font-weight:600}
.ok{color:var(--ac)}.no{color:var(--bad)}
.top{display:flex;justify-content:space-between;align-items:center;gap:8px}
.pl{flex:1;padding:8px 10px;border-radius:10px;border:2px solid var(--bd);text-align:center}
.pl.on{border-color:var(--ac)}
.hs{letter-spacing:2px}
.bar{height:5px;background:var(--bd);border-radius:9px;margin-top:10px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--ac);width:100%;transition:width .25s linear}
.hide{display:none}
textarea{width:100%;font:12px monospace;padding:8px;border-radius:10px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);margin:8px 0}
</style></head><body><main>
<h1>🌍 GeoGuessr Städte-Trainer</h1>
<div id="menu">
<p class="mu">Nenne so viele Städte wie möglich zu jedem Land. Groß-/Kleinschreibung, Akzente und kleine Tippfehler sind egal; deutsche und englische Namen zählen.</p>
<button class="big p" onclick="start(1)">🧍 Singleplayer<br><small>Allein üben, Länder in zufälliger Reihenfolge</small></button>
<button class="big" onclick="start(2)">⚔️ Multiplayer (2 Spieler)<br><small>Abwechselnd antworten · 4 Herzen · 10 Sekunden pro Zug</small></button>
<button class="big" onclick="openLobby()">🌐 Online (Raumcode)<br><small>Zwei Geräte, gemeinsamer Raum</small></button>
<button class="big" onclick="openP()">🔗 Direktverbindung (Codes tauschen)<br><small>Zwei Browser ohne Konto, läuft auch auf GitHub Pages</small></button>
</div>
<div id="lobby" class="card hide"><div class="top"><b>🌐 Online-Raum</b><button onclick="menu()">Zurück</button></div>
<div id="lmsg" class="msg"></div>
<button class="big p" onclick="createRoom()">Raum erstellen</button>
<div class="row"><input id="rc" maxlength="4" placeholder="Raumcode" autocomplete="off" style="text-transform:uppercase"><button onclick="joinRoom()">Beitreten</button></div></div>
<div id="p2p" class="card hide"><div class="top"><b>🔗 Direktverbindung</b><button onclick="menu()">Zurück</button></div>
<div id="pmsg" class="msg"></div>
<div id="p0"><button class="big p" onclick="pHost()">Ich bin Spieler 1 (Spiel erstellen)</button><button class="big" onclick="pGuest()">Ich bin Spieler 2 (Beitreten)</button></div>
<div id="p1" class="hide"><div class="mu" id="pl1"></div><textarea id="pout" readonly rows="4" onclick="this.select()"></textarea><button onclick="copyOut()">Code kopieren</button>
<div class="mu" id="pl2" style="margin-top:12px"></div><textarea id="pin" rows="4"></textarea><button class="p" id="pgo" onclick="pGo()">OK</button></div></div>
<div id="game" class="hide">
<div id="pls" class="top hide"></div>
<div class="card">
<div class="top"><span class="mu" id="info"></span><button onclick="menu()">Menü</button></div>
<div class="mu" style="margin-top:10px">Nenne Städte in</div>
<div class="land" id="land"></div>
<div class="bar hide" id="bar"><i id="fill"></i></div>
<div class="chips" id="chips"></div>
<div class="msg" id="msg"></div>
<div class="row"><input id="inp" placeholder="Stadt eingeben …" autocomplete="off" autocapitalize="off" spellcheck="false"><button class="p" id="ok" onclick="submit()">OK</button><button id="skip" onclick="skip()">Skip</button></div>
</div></div>
</main>
<script>
const RAW=`Albanien:Tirana,Durrës/Durres,Vlorë/Vlora,Shkodër/Shkodra,Elbasan,Korçë/Korca,Fier,Berat
Andorra:Andorra la Vella,Escaldes-Engordany,Encamp,Sant Julià de Lòria,La Massana,Ordino
Argentinien:Buenos Aires,Córdoba,Rosario,Mendoza,La Plata,Tucumán,Mar del Plata,Salta,Santa Fe,Ushuaia
Australien:Sydney,Melbourne,Brisbane,Perth,Adelaide,Canberra,Hobart,Darwin,Gold Coast,Cairns,Newcastle
Bangladesch:Dhaka,Chittagong,Khulna,Rajshahi,Sylhet,Comilla,Rangpur,Barisal
Belgien:Brüssel/Brussels/Bruxelles,Antwerpen/Antwerp,Gent/Ghent,Charleroi,Lüttich/Liège,Brügge/Bruges,Namur,Löwen/Leuven,Mons
Bhutan:Thimphu,Phuntsholing,Paro,Punakha,Gelephu
Bolivien:La Paz,Santa Cruz,Cochabamba,Sucre,Oruro,Potosí,Tarija,El Alto
Botswana:Gaborone,Francistown,Maun,Molepolole,Serowe,Kasane
Brasilien:São Paulo,Rio de Janeiro,Brasília,Salvador,Fortaleza,Belo Horizonte,Manaus,Curitiba,Recife,Porto Alegre,Belém
Bulgarien:Sofia,Plowdiw/Plovdiv,Warna/Varna,Burgas,Russe/Ruse,Stara Zagora,Pleven,Weliko Tarnowo/Veliko Tarnovo
Kambodscha:Phnom Penh,Siem Reap,Battambang,Sihanoukville,Kampot,Kratie
Kanada:Toronto,Montreal,Vancouver,Calgary,Edmonton,Ottawa,Winnipeg,Québec/Quebec,Halifax,Victoria,Saskatoon,Whitehorse,Yellowknife
Chile:Santiago,Valparaíso,Concepción,Antofagasta,Temuco,Punta Arenas,Iquique,La Serena,Puerto Montt
Kolumbien:Bogotá,Medellín,Cali,Barranquilla,Cartagena,Bucaramanga,Cúcuta,Pereira,Santa Marta
Kroatien:Zagreb,Split,Rijeka,Osijek,Zadar,Dubrovnik,Pula,Slavonski Brod
Tschechien:Prag/Praha,Brünn/Brno,Ostrava,Pilsen/Plzeň,Liberec,Olomouc,Budweis/České Budějovice,Hradec Králové
Dänemark:Kopenhagen/København/Copenhagen,Aarhus,Odense,Aalborg,Esbjerg,Roskilde,Kolding,Horsens
Dominikanische Republik:Santo Domingo,Santiago de los Caballeros,Puerto Plata,La Romana,San Pedro de Macorís,Punta Cana
Ecuador:Quito,Guayaquil,Cuenca,Ambato,Loja,Manta,Machala,Riobamba
Estland:Tallinn,Tartu,Narva,Pärnu,Kohtla-Järve,Viljandi
Eswatini:Mbabane,Manzini,Lobamba,Siteki,Piggs Peak
Finnland:Helsinki,Espoo,Tampere,Vantaa,Oulu,Turku,Jyväskylä,Lahti,Rovaniemi
Frankreich:Paris,Marseille,Lyon,Toulouse,Nizza/Nice,Nantes,Straßburg/Strasbourg,Montpellier,Bordeaux,Lille,Rennes
Deutschland:Berlin,Hamburg,München/Munich,Köln/Cologne,Frankfurt,Stuttgart,Düsseldorf,Leipzig,Dortmund,Essen,Bremen,Dresden,Hannover,Nürnberg
Ghana:Accra,Kumasi,Tamale,Takoradi,Cape Coast,Sunyani,Ho,Koforidua
Griechenland:Athen/Athens,Thessaloniki,Patras,Heraklion,Larisa,Volos,Ioannina,Rhodos/Rhodes
Grönland:Nuuk,Sisimiut,Ilulissat,Qaqortoq,Aasiaat,Tasiilaq
Guatemala:Guatemala-Stadt/Guatemala City,Quetzaltenango,Antigua,Escuintla,Cobán,Flores
Ungarn:Budapest,Debrecen,Szeged,Miskolc,Pécs,Győr,Nyíregyháza,Kecskemét
Island:Reykjavík,Akureyri,Keflavík,Hafnarfjörður,Selfoss,Húsavík
Indien:Mumbai,Delhi,Bangalore/Bengaluru,Hyderabad,Chennai,Kolkata,Ahmedabad,Pune,Jaipur,Lucknow,Surat
Indonesien:Jakarta,Surabaya,Bandung,Medan,Semarang,Makassar,Palembang,Denpasar,Yogyakarta
Irland:Dublin,Cork,Limerick,Galway,Waterford,Drogheda,Kilkenny,Sligo
Israel:Jerusalem,Tel Aviv,Haifa,Beerscheba/Beer Sheva,Netanja/Netanya,Eilat,Aschdod/Ashdod,Nazareth
Italien:Rom/Roma,Mailand/Milano,Neapel/Napoli,Turin/Torino,Palermo,Genua/Genova,Bologna,Florenz/Firenze,Venedig/Venezia,Bari
Japan:Tokio/Tokyo,Osaka,Yokohama,Nagoya,Sapporo,Kyoto,Fukuoka,Kobe,Hiroshima,Sendai
Jordanien:Amman,Zarqa,Irbid,Akaba/Aqaba,Madaba,Salt,Jerash
Kenia:Nairobi,Mombasa,Kisumu,Nakuru,Eldoret,Malindi
Kirgisistan:Bischkek/Bishkek,Osch/Osh,Dschalalabad/Jalal-Abad,Karakol,Tokmok
Lettland:Riga,Daugavpils,Liepāja,Jelgava,Jūrmala,Ventspils
Lesotho:Maseru,Teyateyaneng,Mafeteng,Hlotse,Mohales Hoek
Litauen:Vilnius,Kaunas,Klaipėda,Šiauliai,Panevėžys,Alytus
Luxemburg:Luxemburg/Luxembourg,Esch-sur-Alzette,Differdingen/Differdange,Düdelingen/Dudelange,Ettelbrück/Ettelbruck
Madagaskar:Antananarivo,Toamasina,Antsirabe,Mahajanga,Fianarantsoa,Toliara
Malaysia:Kuala Lumpur,George Town,Johor Bahru,Ipoh,Kota Kinabalu,Kuching,Malakka/Malacca,Shah Alam
Malta:Valletta,Sliema,St. Julians,Mdina,Birkirkara,Mosta
Mexiko:Mexiko-Stadt/Mexico City/Ciudad de México,Guadalajara,Monterrey,Puebla,Tijuana,León,Cancún,Mérida,Oaxaca
Mongolei:Ulaanbaatar/Ulan Bator,Erdenet,Darchan/Darkhan,Choibalsan,Mörön,Khovd
Montenegro:Podgorica,Nikšić,Budva,Kotor,Bar,Herceg Novi
Nepal:Kathmandu,Pokhara,Lalitpur/Patan,Biratnagar,Bhaktapur
Neuseeland:Auckland,Wellington,Christchurch,Hamilton,Dunedin,Queenstown,Tauranga,Napier
Niederlande:Amsterdam,Rotterdam,Den Haag/The Hague,Utrecht,Eindhoven,Groningen,Tilburg,Almere,Breda
Nigeria:Lagos,Kano,Ibadan,Abuja,Port Harcourt,Benin City,Kaduna,Enugu,Maiduguri
Nordmazedonien:Skopje,Bitola,Kumanovo,Prilep,Tetovo,Ohrid
Norwegen:Oslo,Bergen,Trondheim,Stavanger,Tromsø,Kristiansand,Drammen,Bodø,Ålesund
Österreich:Wien/Vienna,Graz,Linz,Salzburg,Innsbruck,Klagenfurt,Villach,Bregenz
Pakistan:Karachi,Lahore,Islamabad,Faisalabad,Rawalpindi,Peshawar,Multan,Quetta
Panama:Panama-Stadt/Panama City,Colón,David,Santiago
Paraguay:Asunción,Ciudad del Este,Encarnación,Luque,San Lorenzo
Peru:Lima,Arequipa,Trujillo,Cusco/Cuzco,Chiclayo,Iquitos,Piura,Huancayo
Philippinen:Manila,Quezon City,Davao,Cebu,Zamboanga,Baguio,Iloilo,Cagayan de Oro
Polen:Warschau/Warszawa/Warsaw,Krakau/Kraków,Lodz/Łódź,Breslau/Wrocław,Posen/Poznań,Danzig/Gdańsk,Stettin/Szczecin,Lublin
Portugal:Lissabon/Lisboa/Lisbon,Porto,Braga,Coimbra,Faro,Funchal,Setúbal,Évora
Ruanda:Kigali,Butare/Huye,Gisenyi/Rubavu,Musanze/Ruhengeri,Gitarama/Muhanga
Rumänien:Bukarest/București/Bucharest,Cluj-Napoca,Timișoara,Iași,Constanța,Brașov,Craiova,Galați
Russland:Moskau/Moskva/Moscow,Sankt Petersburg/Saint Petersburg,Nowosibirsk/Novosibirsk,Jekaterinburg/Yekaterinburg,Kasan/Kazan,Nischni Nowgorod/Nizhny Novgorod,Wladiwostok/Vladivostok,Samara,Omsk
Schweden:Stockholm,Göteborg/Gothenburg,Malmö,Uppsala,Linköping,Örebro,Västerås,Umeå
Schweiz:Zürich/Zurich,Genf/Genève/Geneva,Basel,Bern/Berne,Lausanne,Luzern/Lucerne,St. Gallen,Lugano
Senegal:Dakar,Touba,Thiès,Saint-Louis,Kaolack,Ziguinchor
Serbien:Belgrad/Beograd/Belgrade,Novi Sad,Niš/Nis,Kragujevac,Subotica,Čačak
Slowakei:Bratislava/Pressburg,Košice/Kosice,Prešov,Žilina,Nitra,Banská Bystrica
Slowenien:Ljubljana/Laibach,Maribor,Celje,Kranj,Koper,Novo Mesto
Spanien:Madrid,Barcelona,Valencia,Sevilla/Seville,Saragossa/Zaragoza,Málaga,Bilbao,Palma,Las Palmas
Sri Lanka:Colombo,Kandy,Galle,Jaffna,Negombo,Trincomalee
Südafrika:Johannesburg,Kapstadt/Cape Town,Durban,Pretoria,Port Elizabeth/Gqeberha,Bloemfontein,East London,Pietermaritzburg
Südkorea:Seoul,Busan,Incheon,Daegu,Daejeon,Gwangju,Ulsan,Suwon
Taiwan:Taipeh/Taipei,Kaohsiung,Taichung,Tainan,Hsinchu,Hualien
Thailand:Bangkok,Chiang Mai,Phuket,Pattaya,Nakhon Ratchasima,Hat Yai,Udon Thani,Khon Kaen
Tunesien:Tunis,Sfax,Sousse,Kairouan,Bizerte,Gabès
Türkei:Istanbul,Ankara,Izmir,Bursa,Antalya,Adana,Konya,Gaziantep,Trabzon
Uganda:Kampala,Gulu,Entebbe,Jinja,Mbarara,Mbale
Ukraine:Kiew/Kyiv/Kiev,Charkiw/Kharkiv,Odessa/Odesa,Dnipro,Lwiw/Lviv,Saporischschja/Zaporizhzhia,Mykolajiw/Mykolaiv,Tschernihiw/Chernihiv
Ungarn2:x
Uruguay:Montevideo,Salto,Paysandú,Punta del Este,Rivera,Colonia del Sacramento
USA:New York,Los Angeles,Chicago,Houston,Phoenix,Philadelphia,San Antonio,San Diego,Dallas,San Francisco,Seattle,Miami,Boston,Denver,Las Vegas,Atlanta
Vereinigte Arabische Emirate:Dubai,Abu Dhabi,Sharjah/Schardscha,Ajman,Al Ain,Fujairah,Ras al-Khaimah
Vereinigtes Königreich:London,Birmingham,Manchester,Glasgow,Liverpool,Edinburgh,Leeds,Bristol,Cardiff,Belfast,Sheffield
Vietnam:Hanoi,Ho-Chi-Minh-Stadt/Ho Chi Minh City/Saigon,Da Nang,Hai Phong,Hue,Nha Trang,Can Tho,Dalat
Weißrussland:Minsk,Gomel/Homel,Mogilev/Mahiljou,Witebsk/Vitebsk,Grodno/Hrodna,Brest
Bosnien und Herzegowina:Sarajevo,Banja Luka,Tuzla,Zenica,Mostar,Bihać
Costa Rica:San José,Limón,Alajuela,Cartago,Liberia,Heredia
Laos:Vientiane,Luang Prabang,Pakse,Savannakhet,Vang Vieng
Ägypten:Kairo/Cairo,Alexandria/Alexandrien,Gizeh/Giza,Luxor,Assuan/Aswan,Hurghada,Port Said,Sharm el-Sheikh`;
const D=RAW.split("\n").filter(l=>!l.startsWith("Ungarn2")).map(l=>{const i=l.indexOf(":");return{n:l.slice(0,i),c:l.slice(i+1).split(",").map(x=>x.split("/").map(norm))}});
function norm(s){return s.toLowerCase().replace(/ß/g,"ss").replace(/ø/g,"o").replace(/æ/g,"ae").replace(/ł/g,"l").replace(/đ/g,"d").replace(/ı/g,"i").normalize("NFD").replace(/[\u0300-\u036f]/g,"").replace(/[^a-z0-9]/g,"")}
// Anzeigenamen separat (erste Variante je Stadt)
const SHOW=RAW.split("\n").filter(l=>!l.startsWith("Ungarn2")).map(l=>l.slice(l.indexOf(":")+1).split(",").map(x=>x.split("/")[0]));
const EXTRA=`Deutschland:Duisburg,Bochum,Wuppertal,Bielefeld,Bonn,Münster,Karlsruhe,Mannheim,Augsburg,Wiesbaden,Gelsenkirchen,Mönchengladbach,Braunschweig,Chemnitz,Kiel,Aachen,Halle,Magdeburg,Freiburg,Krefeld,Lübeck,Oberhausen,Erfurt,Mainz,Rostock,Kassel,Hagen,Saarbrücken,Potsdam,Ludwigshafen,Oldenburg,Leverkusen,Osnabrück,Heidelberg,Darmstadt,Regensburg,Ingolstadt,Würzburg
USA:Austin,Jacksonville,Fort Worth,Columbus,Charlotte,Indianapolis,Detroit,El Paso,Nashville,Portland,Oklahoma City,Memphis,Louisville,Baltimore,Milwaukee,Albuquerque,Tucson,Fresno,Sacramento,Kansas City,Omaha,Colorado Springs,Raleigh,Minneapolis,Tampa,New Orleans,Cleveland,Honolulu,Anchorage,Pittsburgh,Cincinnati,St. Louis,Salt Lake City,Orlando,Boise,Santa Fe,Washington D.C./Washington,Richmond,Buffalo
Frankreich:Toulon,Grenoble,Dijon,Angers,Nîmes,Le Havre,Saint-Étienne,Reims,Clermont-Ferrand,Aix-en-Provence,Brest,Tours,Amiens,Limoges,Perpignan,Metz,Besançon,Orléans,Rouen,Mulhouse,Caen,Nancy,Avignon,Poitiers,La Rochelle,Cannes,Ajaccio,Bastia,Calais,Biarritz,Pau,Annecy,Chambéry,Troyes,Dunkerque,Saint-Malo,Colmar,Carcassonne
Italien:Catania,Verona,Messina,Padua/Padova,Trieste,Taranto,Brescia,Parma,Modena,Reggio Calabria,Perugia,Livorno,Cagliari,Ravenna,Foggia,Rimini,Salerno,Ferrara,Sassari,Latina,Bergamo,Siracusa,Pescara,Trient/Trento,Vicenza,Bozen/Bolzano,Udine,Ancona,Lecce,Como,Pisa,Siena,Pompeji/Pompei,Matera,Aosta,Cosenza,Catanzaro,Olbia
Spanien:Murcia,Alicante,Córdoba,Valladolid,Vigo,Gijón,Granada,A Coruña/La Coruña,Vitoria,Elche,Oviedo,Badalona,Cartagena,Terrassa,Jerez de la Frontera,Sabadell,Santa Cruz de Tenerife,Pamplona,Almería,San Sebastián/Donostia,Burgos,Santander,Castellón,Albacete,Logroño,Badajoz,Salamanca,León,Tarragona,Huelva,Cádiz,Toledo,Marbella,Ibiza,Lleida,Girona,Santiago de Compostela,Ceuta
Brasilien:Goiânia,Guarulhos,Campinas,São Luís,Maceió,Natal,Teresina,Campo Grande,João Pessoa,Osasco,Santo André,Ribeirão Preto,Uberlândia,Contagem,Sorocaba,Aracaju,Feira de Santana,Cuiabá,Joinville,Juiz de Fora,Londrina,Niterói,Florianópolis,Santos,Vitória,Porto Velho,Macapá,Rio Branco,Boa Vista,Palmas,Foz do Iguaçu,Petrópolis,Blumenau,Caxias do Sul,Pelotas,Santarém
Indien:Kanpur,Nagpur,Indore,Thane,Bhopal,Visakhapatnam,Patna,Vadodara,Ghaziabad,Ludhiana,Agra,Nashik,Faridabad,Meerut,Rajkot,Varanasi,Srinagar,Aurangabad,Amritsar,Allahabad/Prayagraj,Ranchi,Coimbatore,Jabalpur,Gwalior,Vijayawada,Jodhpur,Madurai,Raipur,Kota,Chandigarh,Guwahati,Thiruvananthapuram,Kochi,Mysore,Panaji/Goa,Bhubaneswar,Dehradun,Shimla,Leh,Udaipur,Puducherry
Mexiko:Ciudad Juárez,Zapopan,Nezahualcóyotl,Chihuahua,Mexicali,Culiacán,Hermosillo,Saltillo,Aguascalientes,Morelia,San Luis Potosí,Querétaro,Reynosa,Toluca,Acapulco,Veracruz,Villahermosa,Tampico,Cuernavaca,Tuxtla Gutiérrez,Durango,Torreón,Mazatlán,Matamoros,La Paz,Campeche,Chetumal,Tepic,Zacatecas,Colima,Xalapa,Pachuca,Tlaxcala,Ensenada,Puerto Vallarta,San Cristóbal de las Casas,Playa del Carmen,Cabo San Lucas
Japan:Kawasaki,Saitama,Kitakyushu,Chiba,Sakai,Niigata,Hamamatsu,Kumamoto,Sagamihara,Shizuoka,Okayama,Kagoshima,Hachioji,Utsunomiya,Matsuyama,Kanazawa,Himeji,Nagasaki,Naha,Nara,Toyama,Aomori,Akita,Morioka,Fukushima,Nagano,Gifu,Wakayama,Tottori,Matsue,Yamaguchi,Tokushima,Takamatsu,Saga,Oita,Miyazaki,Hakodate,Asahikawa,Nikko
Russland:Tscheljabinsk/Chelyabinsk,Ufa,Rostow am Don/Rostov-on-Don,Krasnojarsk/Krasnoyarsk,Perm,Woronesch/Voronezh,Wolgograd/Volgograd,Krasnodar,Saratow/Saratov,Tjumen/Tyumen,Toljatti/Tolyatti,Ischewsk/Izhevsk,Barnaul,Uljanowsk/Ulyanovsk,Irkutsk,Chabarowsk/Khabarovsk,Jaroslawl/Yaroslavl,Machatschkala/Makhachkala,Tomsk,Orenburg,Kemerowo/Kemerovo,Rjasan/Ryazan,Astrachan/Astrakhan,Pensa/Penza,Lipezk/Lipetsk,Kirow/Kirov,Tula,Kaliningrad/Königsberg,Kursk,Stawropol/Stavropol,Sotschi/Sochi,Murmansk,Archangelsk/Arkhangelsk,Wladimir/Vladimir,Tschita/Chita,Smolensk,Jakutsk/Yakutsk,Magadan,Surgut,Norilsk,Pskow/Pskov
Kanada:Mississauga,Brampton,Hamilton,Surrey,Laval,London,Markham,Kitchener,Windsor,Gatineau,Regina,St. John's,Kelowna,Barrie,Sherbrooke,Abbotsford,Kingston,Thunder Bay,Trois-Rivières,Moncton,Fredericton,Charlottetown,Sudbury,Red Deer,Lethbridge,Nanaimo,Kamloops,Banff,Jasper,Iqaluit,Prince George,Medicine Hat,Brandon,Saint John,Niagara Falls,Whistler,Dawson City
Australien:Wollongong,Geelong,Townsville,Launceston,Alice Springs,Ballarat,Bendigo,Toowoomba,Mackay,Rockhampton,Bunbury,Bundaberg,Wagga Wagga,Mildura,Albury,Shepparton,Gladstone,Tamworth,Orange,Dubbo,Geraldton,Kalgoorlie,Broome,Port Hedland,Mount Isa,Port Lincoln,Mount Gambier,Coffs Harbour,Port Macquarie,Sunshine Coast,Katherine,Devonport,Burnie,Broken Hill,Karratha,Whyalla,Byron Bay,Esperance
Vereinigtes Königreich:Nottingham,Leicester,Newcastle,Southampton,Portsmouth,Brighton,Plymouth,Aberdeen,Swansea,Dundee,Inverness,Norwich,Oxford,Cambridge,York,Exeter,Bath,Coventry,Hull,Stoke-on-Trent,Derby,Wolverhampton,Sunderland,Reading,Bournemouth,Ipswich,Newport,Stirling,Perth,Lincoln,Canterbury,Carlisle,Lancaster,Derry/Londonderry,Lisburn,Wrexham,Truro,Durham
Türkei:Kayseri,Mersin,Eskişehir,Diyarbakır,Samsun,Denizli,Şanlıurfa,Adapazarı,Malatya,Kahramanmaraş,Erzurum,Van,Batman,Elazığ,Sivas,Manisa,Gebze,Balıkesir,Tarsus,Kütahya,Çanakkale,Edirne,Bodrum,Marmaris,Fethiye,Alanya,Kuşadası,Ordu,Rize,Giresun,Hatay/Antakya,Mardin,Kars,Ağrı,Sinop,Bolu,Zonguldak,Nevşehir,Aksaray
Indonesien:Tangerang,Depok,Bekasi,Bogor,Batam,Pekanbaru,Bandar Lampung,Padang,Malang,Samarinda,Balikpapan,Banjarmasin,Pontianak,Manado,Surakarta/Solo,Cirebon,Jambi,Mataram,Kupang,Ambon,Jayapura,Palu,Kendari,Banda Aceh,Bengkulu,Serang,Tasikmalaya,Pangkal Pinang,Palangka Raya,Gorontalo,Sorong,Ternate,Magelang,Probolinggo,Singkawang,Tarakan,Labuan Bajo,Ubud,Merauke
Argentinien:Quilmes,Bahía Blanca,Resistencia,Posadas,Neuquén,Corrientes,San Juan,Santiago del Estero,Paraná,Jujuy,Formosa,San Luis,Río Cuarto,Comodoro Rivadavia,Río Gallegos,Bariloche,Catamarca,La Rioja,Rawson,Viedma,Trelew,Puerto Madryn,El Calafate,Río Grande,Tandil,Concordia,Santa Rosa,Villa Carlos Paz,San Rafael,Olavarría,Gualeguaychú,Tigre,Lanús,Avellaneda,Pergamino,Zárate,Rafaela
Polen:Bydgoszcz/Bromberg,Białystok,Katowice/Kattowitz,Gdynia/Gdingen,Częstochowa/Tschenstochau,Radom,Toruń/Thorn,Sosnowiec,Kielce,Rzeszów,Gliwice/Gleiwitz,Zabrze,Olsztyn/Allenstein,Bielsko-Biała,Bytom/Beuthen,Zielona Góra,Rybnik,Opole/Oppeln,Tychy,Gorzów Wielkopolski,Elbląg/Elbing,Płock,Wałbrzych,Włocławek,Tarnów,Chorzów,Koszalin,Kalisz,Legnica/Liegnitz,Grudziądz,Słupsk,Zakopane,Przemyśl,Suwałki,Zamość,Malbork/Marienburg,Oświęcim/Auschwitz,Kołobrzeg/Kolberg
Südafrika:Soweto,Benoni,Tembisa,Vereeniging,Welkom,Polokwane,Rustenburg,Nelspruit/Mbombela,Kimberley,George,Stellenbosch,Paarl,Upington,Mthatha,Richards Bay,Newcastle,Emalahleni/Witbank,Potchefstroom,Klerksdorp,Mahikeng,Knysna,Hermanus,Oudtshoorn,Springbok,Kuruman,Bethlehem,Kroonstad,Ladysmith,Margate,Port Shepstone,Makhanda/Grahamstown,Graaff-Reinet,Beaufort West,Vryburg,Musina,Thohoyandou,Ermelo,Secunda,Saldanha
Südkorea:Changwon,Seongnam,Goyang,Yongin,Bucheon,Cheongju,Ansan,Jeonju,Anyang,Cheonan,Pohang,Uijeongbu,Siheung,Gimhae,Paju,Gimpo,Hwaseong,Gumi,Jeju,Chuncheon,Gangneung,Wonju,Mokpo,Yeosu,Suncheon,Gyeongju,Andong,Sokcho,Jinju,Tongyeong,Iksan,Gunsan,Asan,Gwangmyeong,Yangsan,Geoje,Pyeongtaek,Namyangju,Donghae
Kolumbien:Soledad,Ibagué,Soacha,Villavicencio,Bello,Manizales,Pasto,Neiva,Armenia,Montería,Valledupar,Itagüí,Sincelejo,Popayán,Floridablanca,Palmira,Buenaventura,Tunja,Envigado,Tuluá,Riohacha,Florencia,Quibdó,Yopal,Leticia,Mocoa,San Andrés,Barrancabermeja,Girardot,Sogamoso,Duitama,Ipiales,Tumaco,Apartadó,Rionegro,Zipaquirá,Cartago,Sabaneta,Arauca
Thailand:Nonthaburi,Pak Kret,Surat Thani,Chiang Rai,Nakhon Si Thammarat,Nakhon Sawan,Ubon Ratchathani,Songkhla,Lampang,Phitsanulok,Rayong,Chon Buri,Trang,Ayutthaya,Krabi,Hua Hin,Sukhothai,Kanchanaburi,Nakhon Pathom,Lopburi,Pattani,Phetchaburi,Samut Prakan,Samut Sakhon,Koh Samui,Mae Hong Son,Nan,Phrae,Roi Et,Sakon Nakhon,Surin,Buriram,Ranong,Chumphon,Prachuap Khiri Khan,Tak,Mae Sot,Pai,Nong Khai
Philippinen:Caloocan,Taguig,Pasig,Antipolo,Makati,Bacolod,General Santos,Tacloban,Puerto Princesa,Angeles,Olongapo,Dagupan,Batangas,Legazpi,Naga,Tuguegarao,Laoag,Vigan,Butuan,Cotabato,Iligan,Dumaguete,Tagbilaran,Roxas,Kalibo,Boracay,Marawi,Surigao,Ormoc,Lucena,San Fernando,Cabanatuan,Malolos,Tarlac,Santiago,Pagadian,Mandaue,Lapu-Lapu
Ukraine:Krywyj Rih/Kryvyi Rih,Mariupol,Luhansk,Donezk/Donetsk,Winnyzja/Vinnytsia,Cherson/Kherson,Poltawa/Poltava,Tscherkassy/Cherkasy,Sumy,Schytomyr/Zhytomyr,Chmelnyzkyj/Khmelnytskyi,Riwne/Rivne,Iwano-Frankiwsk/Ivano-Frankivsk,Ternopil,Luzk/Lutsk,Uschhorod/Uzhhorod,Tscherniwzi/Chernivtsi,Kropywnyzkyj/Kropyvnytskyi,Kramatorsk,Slowjansk/Sloviansk,Melitopol,Berdjansk/Berdiansk,Nikopol,Bila Zerkwa/Bila Tserkva,Kamjanske/Kamianske,Kertsch/Kerch,Simferopol,Sewastopol/Sevastopol,Jalta/Yalta,Bachmut,Pawlohrad/Pavlohrad,Lyssytschansk/Lysychansk,Mukatschewe/Mukachevo,Drohobytsch/Drohobych,Boryspil,Irpin,Bucha,Tschornobyl/Chernobyl,Pripjat/Pripyat,Feodossija/Feodosia
Niederlande:Nijmegen,Apeldoorn,Haarlem,Arnhem,Enschede,Amersfoort,Zaanstad,Haarlemmermeer,Den Bosch/s-Hertogenbosch,Zwolle,Leiden,Maastricht,Dordrecht,Zoetermeer,Ede,Leeuwarden,Alphen aan den Rijn,Westland,Alkmaar,Emmen,Delft,Venlo,Deventer,Sittard,Helmond,Hilversum,Heerlen,Oss,Amstelveen,Hoorn,Gouda,Vlissingen,Middelburg,Den Helder,Assen,Lelystad,Roermond,Kampen,Texel
Schweden:Helsingborg,Jönköping,Norrköping,Lund,Gävle,Sundsvall,Södertälje,Borås,Eskilstuna,Halmstad,Växjö,Karlstad,Luleå,Östersund,Trollhättan,Kalmar,Falun,Skellefteå,Kristianstad,Karlskrona,Skövde,Uddevalla,Varberg,Landskrona,Nyköping,Motala,Visby,Kiruna,Gällivare,Ystad,Sigtuna,Mora,Härnösand,Lidköping,Trelleborg,Borlänge,Örnsköldsvik,Piteå,Katrineholm
Belgien:Schaerbeek,Anderlecht,Mechelen/Mecheln,Aalst,La Louvière,Kortrijk/Courtrai,Hasselt,Ostende/Oostende,Sint-Niklaas,Tournai/Doornik,Genk,Seraing,Roeselare,Verviers,Mouscron,Beveren,Dendermonde,Turnhout,Dilbeek,Lokeren,Sint-Truiden,Herstal,Geel,Ypern/Ypres/Ieper,Waterloo,Arlon,Spa,Eupen,Sankt Vith/Saint-Vith,Bastogne,Dinant,Knokke,Blankenberge,Lier,Vilvoorde,Wavre,Nivelles,Bouillon,Malmedy
Österreich:Sankt Pölten/St. Pölten,Dornbirn,Wiener Neustadt,Steyr,Feldkirch,Wels,Baden,Leoben,Krems,Traun,Amstetten,Kapfenberg,Lustenau,Mödling,Hallein,Kufstein,Traiskirchen,Schwechat,Braunau,Stockerau,Saalfelden,Tulln,Hohenems,Spittal,Telfs,Ternitz,Bludenz,Bad Ischl,Eisenstadt,Hallstatt,Zell am See,Kitzbühel,Lienz,Ischgl,Sankt Anton/St. Anton,Mayrhofen,Gmunden,Wolfsberg,Bruck an der Mur,Judenburg
Schweiz:Winterthur,Biel/Bienne,Thun,Köniz,La Chaux-de-Fonds,Fribourg/Freiburg,Schaffhausen,Chur,Neuchâtel/Neuenburg,Vernier,Uster,Sitten/Sion,Lancy,Emmen,Kriens,Rapperswil-Jona,Yverdon-les-Bains,Zug,Montreux,Frauenfeld,Wetzikon,Dietikon,Baar,Riehen,Wil,Wädenswil,Aarau,Bellinzona,Locarno,Davos,St. Moritz,Interlaken,Zermatt,Grindelwald,Solothurn,Olten,Baden,Martigny,Vevey,Altdorf,Glarus,Sarnen,Stans,Schwyz,Appenzell,Delémont,Liestal,Herisau
Portugal:Amadora,Vila Nova de Gaia,Queluz,Almada,Aveiro,Viseu,Leiria,Guimarães,Odivelas,Matosinhos,Ponta Delgada,Viana do Castelo,Portimão,Albufeira,Lagos,Tavira,Sintra,Cascais,Oeiras,Santarém,Castelo Branco,Guarda,Beja,Bragança,Vila Real,Portalegre,Covilhã,Fátima,Óbidos,Nazaré,Peniche,Sagres,Angra do Heroísmo,Horta,Sines,Barcelos,Chaves,Vila do Conde,Póvoa de Varzim,Torres Vedras
Rumänien:Oradea,Ploiești,Sibiu,Bacău,Pitești,Arad,Târgu Mureș,Baia Mare,Buzău,Botoșani,Satu Mare,Râmnicu Vâlcea,Suceava,Piatra Neamț,Drobeta-Turnu Severin,Târgu Jiu,Târgoviște,Focșani,Bistrița,Tulcea,Reșița,Slatina,Călărași,Alba Iulia,Giurgiu,Deva,Hunedoara,Zalău,Sfântu Gheorghe,Vaslui,Roman,Turda,Mediaș,Sighișoara,Miercurea Ciuc,Alexandria,Slobozia,Mangalia,Sinaia,Bran
Tschechien:Ústí nad Labem,Pardubice,Zlín,Havířov,Kladno,Most,Opava,Frýdek-Místek,Karviná,Jihlava,Teplitz/Teplice,Děčín,Karlsbad/Karlovy Vary,Chomutov,Jablonec nad Nisou,Mladá Boleslav,Prostějov,Přerov,Česká Lípa,Třebíč,Třinec,Tábor,Znojmo,Příbram,Cheb/Eger,Kolín,Trutnov,Písek,Kroměříž,Šumperk,Vsetín,Kutná Hora,Český Krumlov,Mariánské Lázně,Litoměřice,Telč,Lednice,Nový Jičín
Ungarn:Székesfehérvár,Szombathely,Érd,Sopron,Veszprém,Békéscsaba,Kaposvár,Zalaegerszeg,Eger,Nagykanizsa,Dunaújváros,Szolnok,Tatabánya,Szekszárd,Hódmezővásárhely,Salgótarján,Cegléd,Baja,Esztergom,Gödöllő,Gyula,Keszthely,Siófok,Mosonmagyaróvár,Orosháza,Vác,Szentendre,Tokaj,Hévíz,Balatonfüred,Mohács,Kalocsa,Paks,Ózd,Pápa,Ajka,Komárom,Hajdúszoboszló,Visegrád
Griechenland:Piräus/Piraeus,Peristeri,Kallithea,Kalamaria,Chania,Chalkida,Serres,Alexandroupoli,Xanthi,Katerini,Kalamata,Kavala,Agrinio,Lamia,Komotini,Veria,Kozani,Drama,Chios,Mytilene/Lesbos,Korinth/Corinth,Tripoli,Sparta,Rethymno,Agios Nikolaos,Kerkyra/Korfu/Corfu,Zakynthos,Kefalonia,Naxos,Mykonos,Santorin/Thira/Santorini,Kos,Delphi,Olympia,Nafplio,Trikala,Karditsa,Preveza,Florina,Edessa,Kastoria,Samos
Norwegen:Fredrikstad,Sandnes,Skien,Sarpsborg,Karmøy,Porsgrunn,Haugesund,Sandefjord,Tønsberg,Moss,Arendal,Hamar,Larvik,Halden,Lillehammer,Molde,Harstad,Kongsberg,Gjøvik,Narvik,Kristiansund,Alta,Hammerfest,Vadsø,Kirkenes,Honningsvåg,Svolvær,Mo i Rana,Steinkjer,Namsos,Røros,Flåm,Geilo,Voss,Longyearbyen,Fauske,Mosjøen,Brønnøysund,Sortland,Egersund
Finnland:Kuopio,Pori,Joensuu,Lappeenranta,Hämeenlinna,Vaasa,Seinäjoki,Rauma,Mikkeli,Kotka,Salo,Porvoo,Kouvola,Kokkola,Hyvinkää,Lohja,Järvenpää,Kajaani,Savonlinna,Kemi,Tornio,Ivalo,Inari,Kittilä,Sodankylä,Mariehamn,Naantali,Jakobstad,Raahe,Varkaus,Iisalmi,Imatra,Heinola,Nurmes,Kemijärvi,Kuusamo,Loviisa,Hanko
Dänemark:Frederiksberg,Randers,Viborg,Silkeborg,Herning,Helsingør,Næstved,Fredericia,Hillerød,Holbæk,Køge,Slagelse,Hjørring,Svendborg,Sønderborg,Vejle,Haderslev,Skive,Thisted,Ringsted,Frederikshavn,Skagen,Rønne,Nyborg,Ribe,Ebeltoft,Grenaa,Nykøbing Falster,Aabenraa,Tønder,Varde,Ikast,Holstebro,Kalundborg,Korsør,Faaborg,Maribo
Chile:Viña del Mar,Rancagua,Talca,Arica,Chillán,Los Ángeles,Calama,Osorno,Valdivia,Copiapó,Coquimbo,Quilpué,Puente Alto,Maipú,Curicó,San Antonio,Coyhaique,Castro,Ancud,Puerto Natales,Pucón,Villarrica,Angol,Linares,Ovalle,Vallenar,San Pedro de Atacama,Tocopilla,Taltal,Cauquenes,Melipilla,Los Andes,San Felipe,Quillota,Lota,Coronel,Talcahuano,Puerto Varas,Porvenir`;
EXTRA.split("\n").forEach(l=>{const i=l.indexOf(":"),k=D.findIndex(d=>d.n==l.slice(0,i));if(k<0)return;l.slice(i+1).split(",").forEach(x=>{const v=x.split("/").map(norm);if(!D[k].c.some(c=>c.includes(v[0]))){D[k].c.push(v);SHOW[k].push(x.split("/")[0])}})});
function lev(a,b){const m=[...Array(b.length+1).keys()];for(let i=1;i<=a.length;i++){let p=m[0];m[0]=i;for(let j=1;j<=b.length;j++){const t=m[j];m[j]=Math.min(m[j]+1,m[j-1]+1,p+(a[i-1]==b[j-1]?0:1));p=t}}return m[b.length]}
function match(ci,q){const c=D[ci].c;for(let i=0;i<c.length;i++)if(c[i].includes(q))return i;
if(q.length>=6)for(let i=0;i<c.length;i++)if(c[i].some(v=>v.length>=6&&lev(v,q)<=1))return i;return -1}
const $=id=>document.getElementById(id);
let mode,order,pos,ci,found,hearts,turn,starter,timer,left,locked;
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
function menu(){clearInterval(timer);clearInterval(tmr);if(unsub){unsub();unsub=null}R=null;mode=0;if(pc){try{pc.close()}catch(e){}pc=null}P2P=0;$("lobby").classList.add("hide");$("menu").classList.remove("hide");$("game").classList.add("hide")}
function start(m){mode=m;order=shuffle(D.map((_,i)=>i));pos=-1;hearts=[4,4];starter=0;$("menu").classList.add("hide");$("game").classList.remove("hide");
$("pls").classList.toggle("hide",m==1);$("bar").classList.toggle("hide",m==1);$("skip").textContent=m==1?"Skip":"Aufgeben (−♥)";next()}
function next(){pos++;if(pos>=order.length){order=shuffle(order);pos=0}ci=order[pos];found=[];locked=false;turn=mode==2?starter:0;if(mode==2)starter^=1;
$("land").textContent=D[ci].n;msg("");$("inp").disabled=false;$("inp").value="";$("ok").disabled=$("skip").disabled=false;draw();resetTimer();$("inp").focus()}
function draw(){$("chips").innerHTML=found.map(i=>`<span class="chip">${SHOW[ci][i]}</span>`).join("");
$("info").textContent=mode==1?`Land ${pos+1} · ${found.length}/${D[ci].c.length} bekannte Städte`:`${found.length} genannt`;
if(mode==2)$("pls").innerHTML=[0,1].map(p=>`<div class="pl ${turn==p&&!locked?"on":""}">Spieler ${p+1}<div class="hs">${"❤️".repeat(hearts[p])}${"🖤".repeat(4-hearts[p])}</div></div>`).join("")}
function msg(t,c){const m=$("msg");m.textContent=t;m.className="msg "+(c||"")}
function resetTimer(){clearInterval(timer);if(mode!=2)return;left=10;bar();timer=setInterval(()=>{left-=.25;bar();if(left<=0){clearInterval(timer);giveUp("Zeit abgelaufen!")}},250)}
function bar(){$("fill").style.width=Math.max(0,left/10*100)+"%"}
function submit(){if(mode==3)return oSubmit();if(locked)return;const q=norm($("inp").value);if(!q)return;const i=match(ci,q);$("inp").value="";
if(i<0){msg("✗ Nicht in der Liste für dieses Land","no");return}
if(found.includes(i)){msg("Schon genannt!","no");return}
found.push(i);msg("✓ "+SHOW[ci][i],"ok");
if(found.length==D[ci].c.length){locked=true;msg("🎉 Alle bekannten Städte genannt!","ok");draw();setTimeout(next,1800);clearInterval(timer);return}
if(mode==2){turn^=1;resetTimer()}draw()}
function skip(){if(mode==3)return oGive("Aufgegeben!");if(locked)return;mode==1?next():giveUp("Aufgegeben!")}
function giveUp(why){if(locked)return;locked=true;clearInterval(timer);$("inp").disabled=$("ok").disabled=$("skip").disabled=true;
const rest=SHOW[ci].filter((_,i)=>!found.includes(i)).slice(0,4).join(", ");
hearts[turn]--;draw();
if(hearts[turn]<=0){msg(`🏆 Spieler ${(turn^1)+1} gewinnt! (Spieler ${turn+1} hat alle Herzen verloren)`,"ok");$("skip").disabled=false;$("skip").textContent="Neues Spiel";$("skip").onclick=()=>{$("skip").onclick=skip;start(2)};return}
msg(`${why} Spieler ${turn+1} verliert ein Herz. Noch möglich: ${rest}`,"no");setTimeout(next,3000)}
// ===== Online-Modus (Raumcode, geteilte Datenbank) =====
let db,cid,code,unsub,R,me,tmr,ldl=0,lseq=-1,wr=-1;
try{cid=sessionStorage.cid||(sessionStorage.cid=Math.random().toString(36).slice(2))}catch(e){cid=Math.random().toString(36).slice(2)}
const lm=t=>{$("lmsg").textContent=t};
let P2P=0,pref;const ref=()=>P2P?pref:db.doc("rooms/"+code);
async function openLobby(){$("menu").classList.add("hide");$("lobby").classList.remove("hide");lm("Verbinde …");
if(db===undefined){try{db=typeof claude!="undefined"?await claude.use("db"):null}catch(e){db=null}}
lm(db?"Erstelle einen Raum oder gib den Code deines Gegners ein.":"Online-Modus nicht verfügbar: Du musst in Claude angemeldet sein und die Seite mit Schreibrechten (Contributor) geöffnet haben.")}
async function createRoom(){if(!db)return;const A="ABCDEFGHJKLMNPQRSTUVWXYZ";let c="";
try{for(let n=0;n<5;n++){c=[...Array(4)].map(()=>A[Math.random()*A.length|0]).join("");if(!(await db.doc("rooms/"+c).get()).exists)break}
code=c;await ref().set({host:cid,guest:"",hearts:[4,4],turn:0,starter:0,ci:Math.random()*D.length|0,found:[],st:"wait",seq:0,last:-1,by:0,lose:-1,why:"",rest:""});enter(0)}catch(e){lm("Raum konnte nicht erstellt werden (fehlen Schreibrechte?).")}}
async function joinRoom(){if(!db)return;const c=$("rc").value.trim().toUpperCase();if(c.length!=4)return lm("Bitte den 4-stelligen Code eingeben.");
try{code=c;const s=await ref().get();if(!s.exists)return lm("Raum nicht gefunden.");const d=s.data();
if(d.host==cid)return enter(0);if(d.guest&&d.guest!=cid)return lm("Raum ist schon voll.");
if(d.guest!=cid)await ref().update({guest:cid,st:"play",seq:d.seq+1});enter(1)}catch(e){lm("Beitritt fehlgeschlagen (fehlen Schreibrechte?).")}}
function enter(p){me=p;mode=3;wr=-1;lseq=-1;$("lobby").classList.add("hide");$("game").classList.remove("hide");$("pls").classList.remove("hide");$("bar").classList.remove("hide");$("skip").textContent="Aufgeben (−♥)";$("skip").onclick=skip;
unsub=ref().onSnapshot(s=>{if(!s.exists)return;R=s.data();if(R.seq!==lseq){lseq=R.seq;ldl=Date.now()+(R.st=="rev"?3500:10000)}render()},()=>msg("Verbindung zum Raum verloren.","no"));
clearInterval(tmr);tmr=setInterval(tick,250)}
function render(){const d=R;ci=d.ci;$("land").textContent=D[ci].n;
$("pls").innerHTML=[0,1].map(p=>`<div class="pl ${d.turn==p&&d.st=="play"?"on":""}">${p==me?"Du":"Gegner"}<div class="hs">${"❤️".repeat(d.hearts[p])}${"🖤".repeat(4-d.hearts[p])}</div></div>`).join("");
$("chips").innerHTML=d.found.map(i=>`<span class="chip">${SHOW[ci][i]}</span>`).join("");
const mine=d.turn==me&&d.st=="play";$("inp").disabled=$("ok").disabled=$("skip").disabled=!mine;
$("info").textContent="Raum "+code+" · "+d.found.length+" genannt";
let t="",c="ok";
if(d.st=="wait"){t="Warte auf Gegner … Raumcode: "+code}
else if(d.st=="over"){t=`🏆 ${d.lose==me?"Der Gegner gewinnt":"Du gewinnst"}! (${d.lose==me?"Du hast":"Der Gegner hat"} alle Herzen verloren)`}
else if(d.st=="rev"){t=d.lose<0?d.why:`${d.why} ${d.lose==me?"Du verlierst":"Der Gegner verliert"} ein Herz. Noch möglich: ${d.rest}`;c=d.lose<0?"ok":"no"}
else{t=(d.last>=0?`${d.by==me?"Du":"Gegner"}: ✓ ${SHOW[ci][d.last]} · `:"")+(mine?"Du bist dran!":"Gegner ist dran …")}
msg(t,c);if(mine&&!$("inp").disabled)$("inp").focus()}
function tick(){const d=R;if(!d||mode!=3)return;const left=(ldl-Date.now())/1000;$("fill").style.width=Math.max(0,Math.min(100,left/10*100))+"%";
if(d.st=="play"&&left<=0)oGive("Zeit abgelaufen!");
if(d.st=="rev"&&me==0&&left<=0)nextRound()}
function oSubmit(){const d=R;if(!d||d.st!="play"||d.turn!=me)return;const q=norm($("inp").value);if(!q)return;const i=match(d.ci,q);$("inp").value="";
if(i<0)return msg("✗ Nicht in der Liste für dieses Land","no");if(d.found.includes(i))return msg("Schon genannt!","no");
const f=d.found.concat(i),full=f.length==D[d.ci].c.length;wr=d.seq;
ref().update({found:f,turn:me^1,last:i,by:me,seq:d.seq+1,st:full?"rev":"play",lose:-1,why:full?"🎉 Alle bekannten Städte genannt, kein Herz verloren.":""})}
function oGive(why){const d=R;if(!d||d.st!="play"||wr==d.seq)return;
if(d.turn!=me&&!(me==0&&Date.now()>ldl+3000))return;wr=d.seq;
const h=d.hearts.slice();h[d.turn]--;const rest=SHOW[d.ci].filter((_,i)=>!d.found.includes(i)).slice(0,4).join(", ");
ref().update({hearts:h,seq:d.seq+1,st:h[d.turn]<=0?"over":"rev",lose:d.turn,why:why,rest:rest})}
function nextRound(){const d=R;if(!d||d.st!="rev"||me!=0||wr==d.seq)return;wr=d.seq;const s=d.starter^1;
ref().update({ci:Math.random()*D.length|0,found:[],turn:s,starter:s,st:"play",seq:d.seq+1,last:-1,lose:-1,why:"",rest:""})}
// ===== Direktverbindung (WebRTC, Codes per Hand tauschen) =====
let pc,ch,prole,cbk;
const pm=t=>{$("pmsg").textContent=t};
const enc=d=>btoa(unescape(encodeURIComponent(JSON.stringify(d))));
const dec=s=>JSON.parse(decodeURIComponent(escape(atob(s.trim()))));
function newPC(){pc=new RTCPeerConnection({iceServers:[{urls:"stun:stun.l.google.com:19302"}]});pc.onconnectionstatechange=()=>{if(pc&&pc.connectionState=="failed")pm("Verbindung fehlgeschlagen. Versucht es ohne VPN oder beide im selben WLAN.")}}
const gathered=()=>new Promise(r=>{if(pc.iceGatheringState=="complete")return r();pc.onicegatheringstatechange=()=>{if(pc.iceGatheringState=="complete")r()};setTimeout(r,4000)});
const pshow=()=>{$("p0").classList.add("hide");$("p1").classList.remove("hide")};
function openP(){$("menu").classList.add("hide");$("p2p").classList.remove("hide");$("p0").classList.remove("hide");$("p1").classList.add("hide");$("pout").value=$("pin").value="";pm("Einer von euch ist Spieler 1 und erstellt das Spiel, der andere ist Spieler 2.")}
async function pHost(){try{prole=0;newPC();setCh(pc.createDataChannel("g"));pshow();pm("Code wird erzeugt …");await pc.setLocalDescription(await pc.createOffer());await gathered();
$("pl1").textContent="1. Schicke diesen Code an Spieler 2:";$("pout").value=enc(pc.localDescription);$("pl2").textContent="2. Füge hier den Antwort-Code von Spieler 2 ein:";$("pgo").textContent="Verbinden";pm("")}catch(e){pm("Direktverbindung ist in diesem Browser nicht verfügbar.")}}
function pGuest(){try{prole=1;newPC();pc.ondatachannel=e=>setCh(e.channel);pshow();$("pl1").textContent="";$("pout").value="";$("pl2").textContent="1. Füge hier den Code von Spieler 1 ein:";$("pgo").textContent="Antwort-Code erzeugen";pm("")}catch(e){pm("Direktverbindung ist in diesem Browser nicht verfügbar.")}}
async function pGo(){try{const d=dec($("pin").value);await pc.setRemoteDescription(d);
if(prole==0)return pm("Verbinde …");
await pc.setLocalDescription(await pc.createAnswer());pm("Antwort-Code wird erzeugt …");await gathered();
$("pl1").textContent="2. Schicke diesen Antwort-Code an Spieler 1. Danach verbindet ihr euch automatisch:";$("pout").value=enc(pc.localDescription);pm("Warte auf Spieler 1 …")}catch(e){pm("Code ungültig oder unvollständig.")}}
function copyOut(){const o=$("pout");o.select();(navigator.clipboard?navigator.clipboard.writeText(o.value):Promise.reject()).then(()=>pm("Kopiert!"),()=>pm("Bitte den markierten Text von Hand kopieren."))}
function mkRef(){const push=()=>{if(cbk&&R)cbk({exists:true,data:()=>R})};
return{set:async s=>{R=s;ch.send(JSON.stringify({s}));push()},update:async p=>{R={...R,...p};ch.send(JSON.stringify({u:p}));push()},onSnapshot:f=>{cbk=f;push();return()=>{cbk=null}}}}
function setCh(c){ch=c;
c.onopen=()=>{P2P=1;code="P2P";pref=mkRef();$("p2p").classList.add("hide");enter(prole);
if(prole==0)pref.set({hearts:[4,4],turn:0,starter:0,ci:Math.random()*D.length|0,found:[],st:"play",seq:1,last:-1,by:0,lose:-1,why:"",rest:""})};
c.onmessage=e=>{const m=JSON.parse(e.data);if(m.s)R=m.s;else if(m.u)R={...R,...m.u};if(cbk&&R)cbk({exists:true,data:()=>R})};
c.onclose=()=>{if(mode==3&&P2P)msg("Verbindung getrennt.","no")}}
$("inp").addEventListener("keydown",e=>{if(e.key=="Enter")submit()});
</script></body></html>
