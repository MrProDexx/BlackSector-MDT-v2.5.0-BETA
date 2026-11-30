# BlackSector MDT — v2.5.0 BETA

**FiveM · ESX Legacy / QBCore · HU / EN**

[Magyar dokumentáció](#magyar) · [English documentation](#english)

## Magyar

[Követelmények](#hu-01) | [Telepítés](#hu-02) | [Konfigurálás és jogosultságok](#hu-03) | [Dispatch / riasztási integráció](#hu-04) | [BTK konfigurálása](#hu-05) | [Nyilvános exportok és eventek](#hu-06) | [Nyilvántartások, optimalizálás](#hu-07) | [Asset Escrow / Cfx.re kiadás](#hu-08) | [Hibakeresés és ellenőrzés](#hu-09) | [Frissítés 2.4.1-ről](#hu-10)

**FiveM · ESX Legacy / QBCore · Magyar / angol**

Egyetlen resource, külön rendőrségi, mentőszolgálati és tűzoltósági tabletkezelő felülettel. Béta kiadás: éles használat előtt fejlesztői szerveren tesztelendő. A QBCore-támogatás és az új integrációk szimulált keretrendszer- és adatbázis-válaszokkal ellenőrzöttek, élő FXServeren még nem.

<a id="hu-01"></a>
### Követelmények

- Aktuális FiveM server artifact, ESX Legacy (`es_extended`) **vagy** QBCore (`qb-core`), valamint `oxmysql`.
- JSON-függvényeket (`JSON_VALID`, `JSON_EXTRACT`, `JSON_CONTAINS`, `JSON_OBJECT`) támogató MySQL/MariaDB.
- Hagyományos ESX inventory, qb-inventory, vagy az adott keretrendszert támogató ox_inventory-verzió.
- FiveM beépített Node.js futtatókörnyezet a meglévő jelszóhash-modulhoz. Nincs npm telepítés vagy külső frontend hálózati függőség.

<a id="hu-02"></a>
### Telepítés

1. Másold a `blacksector_mdt` mappát a resources könyvtárba. Ne nevezd át, mert az itemdefiníciók és a példák erre a resource-névre hivatkoznak.
2. Új telepítéskor importáld az `install/schema.sql` fájlt. A meglévő adatokat nem törli.
3. A `config.lua` fájlban állítsd be a `Config.Framework` értékét: `'auto'`, `'esx'` vagy `'qb'`. Automatikus módban pontosan az egyik támogatott core legyen elindítva. Ha mindkettő fut, válassz explicit keretrendszert. A `Config.Locale` lehet `'hu'` vagy `'en'`.
4. A `Config.Jobs` táblában add meg a tényleges jobneveket, a szolgálat kulcsát (`police`, `ems`, `fire`) és a vezetői minimumrangot (`bossGrade`). Nem ACE-hez vagy QB `isboss` jelzőhöz kötött. Több külön jobhoz használható azonos NUI, de az adataik elkülönülnek.
5. Telepítsd az inventory itemet az alábbiak szerint. A mellékelt `install/bs_mdt.png` az MDT item képe.
6. A kiválasztott keretrendszer és inventory az MDT előtt induljon.

#### ESX Legacy

```cfg
ensure oxmysql
ensure es_extended
# Ox használatakor itt induljanak a függőségei és az inventory.
ensure blacksector_mdt
```

- Hagyományos inventory: `Config.Inventory = 'esx'`. Az `install/esx_item.sql` akkor használható, ha az items tábla oszlopai egyeznek; különben a saját inventory szerint hozd létre a `bs_mdt` itemet. A használható item regisztráció automatikus. Az itemkép helye az inventory felületétől függ.
- Alap adatbázis: `users.identifier`, `firstname`, `lastname`, `dateofbirth`, `job`, `job_grade`; `owned_vehicles.owner`, `plate`, `vehicle`. Egyedi oszlopnevekhez a `Config.Database` módosítandó. A karakterazonosítóknak egyezniük kell az ESX és az adatbázis között.

#### QBCore

```cfg
ensure oxmysql
ensure qb-core
ensure qb-inventory
ensure blacksector_mdt
```

- `Config.Framework = 'qb'`, `Config.Inventory = 'qb'` (vagy auto). Az `install/qb_item.lua` részletet illeszd a `qb-core/shared/items.lua` fájl meglévő `QBShared.Items` táblájába. Ne írd felül az egész itemlistát. Az `install/bs_mdt.png` kerüljön a `qb-inventory/html/images/` mappába. Indítsd újra az érintett resource-okat, hogy az új itemdefiníció betöltődjön. A használható itemet az MDT automatikusan regisztrálja.
- Alap adatbázis: `players.citizenid`, JSON `players.charinfo` (`firstname`, `lastname`, `birthdate`) és JSON `players.job` (`name`, `grade.level`); `player_vehicles.citizenid`, `plate`, `vehicle` (modellnév). Egyedi tábla- és oszlopnevek a `Config.QBDatabase` táblában módosíthatók. Más JSON-struktúrához adaptermódosítás szükséges; Qbox/QBX támogatást nem állítunk.
- A QB rang a `job.grade.level`, a szolgálati állapot a `job.onduty` mezőből érkezik. A technikai karakterazonosítók nem jelennek meg az NUI-ban. ESX-ről QB-re váltáskor a korábbi karakterhivatkozások, tulajdonosi adatok és fiókok migrációját külön kell megoldani; nincs automatikus adatkonverzió.

#### ox_inventory

`Config.Inventory = 'ox'`. Az `install/ox_item.lua` részletet illeszd az `ox_inventory/data/items.lua` meglévő táblájába; az itemképet másold az `ox_inventory/web/images/` mappába. A `blacksector_mdt.openMDT` export nyitja meg a tabletet, az item nem fogy el. Csak az adott keretrendszert támogató ox_inventory-verzióval használd. Auto inventory esetén a már elindított ox_inventory élvez elsőbbséget, egyébként a keretrendszer saját inventoryja kerül kiválasztásra.

Ha a `Config.Item` nevet módosítod, az inventory itemdefinícióját is módosítani kell.

<a id="hu-03"></a>
### Konfigurálás és jogosultságok

- `Config.RequireAccountLogin = false`: alapértelmezetten minden megadott job minden rangja közvetlenül belép, ha a szükséges item rendelkezésére áll. A fiók nélküli tagok alapengedélyeit a `Config.DefaultMemberPermissions` szabályozza. Az egyedi fiókjogosultságok elsőbbséget élveznek.
- `Config.RequireAccountLogin = true`: opcionális szolgálati fiókos belépés. A vezetők automatikusan belépnek, és fiókokat hozhatnak létre a kollégáknak. Felhasználónév: 3–40 ASCII betű, szám, `.`, `_`, `-`; jelszó: 8–128 bájt. Csak játékbeli, külön jelszót használjatok.
- Konfigurálható még a `Config.RequireItem`, `Config.RequireDuty`, `Config.LeaderBypassDuty`, `Config.AllowAuditDelete`, `Config.RevokeAccountOnJobChange`, `Config.Tablet`, `Config.SessionSeconds`, `Config.PageSize` és `Config.Command`. A duty ellenőrzés alapból ki van kapcsolva. A vezetői rang a fiókkezelés és naplótörlés feltétele. Minden kérésnél szerveroldali job- és itemellenőrzés történik.
- `locale/hu.lua`, `locale/en.lua`: NUI feliratok és értesítések. A fordítási kulcsokat ne módosítsd. A játékosok által írt iratok, az egyedi BTK-szövegek és rangnevek nem fordulnak le automatikusan.
- `client/notify.lua`: a `BSMDTNotify` függvényben köthető be a saját értesítési export. Alapból a kiválasztott keretrendszer notify-funkciója működik.
- `bsmdt_check <szerver-ID>`: szerverkonzolos job-, rang-, item- és hozzáférés-ellenőrzés. `Config.DebugAccess` bekapcsolja a részletesebb elutasítási diagnosztikát. A parancs nem ír ki karakterazonosítót vagy jelszót.

#### Konfigurációs referencia

Az alábbi alapértékek a 2.5.0 BETA `config.lua` fájljából származnak. Módosítás után indítsd újra az MDT resource-t.

| Beállítás | Alapérték | Leírás |
|---|---|---|
| `Config.Framework` | `'auto'` | Keretrendszer: `auto`, `esx`, `qb`. |
| `Config.Inventory` | `'auto'` | Inventory: `auto`, `ox`, `esx`, `qb`; egyezzen a keretrendszerrel. |
| `Config.Locale` | `'hu'` | A teljes felület és az értesítések nyelve: `hu` vagy `en`. |
| `Config.Item` | `'bs_mdt'` | A tablet inventory-item neve. |
| `Config.RequireItem` | `true` | A tablet használatához szükséges az item. |
| `Config.RequireDuty` | `false` | Szolgálati állapot ellenőrzése. |
| `Config.LeaderBypassDuty` | `true` | A vezető mentesülhet a duty ellenőrzése alól. |
| `Config.RequireAccountLogin` | `false` | Közvetlen belépés; `true` esetén a nem vezetőknek jelszó kell. |
| `Config.DefaultMemberPermissions` | `view = true`, `write = true`, `archive = false` | Fiók nélküli tagok alapértelmezett modulengedélyei. Íráshoz és archiváláshoz olvasás is kell. |
| `Config.MemberReadOnlyModules` | `penal`, `protocols` | Fiók nélküli tagok számára alapból csak olvasható modulok; a személy- és járműkeresés is csak olvasható. |
| `Config.AllowAuditDelete` | `true` | A vezetők törölhetik a hozzáférési előzményeket. |
| `Config.RevokeAccountOnJobChange` | `true` | Valódi frakcióváltáskor a korábbi szolgálati fiók és engedélyek törlődnek. |
| `Config.Command` | `false` | Opcionális megnyitóparancs, például `'mdt'`. Nem kerüli meg az ellenőrzéseket. |
| `Config.SessionSeconds` | `1800` | Munkamenet-időtúllépés másodpercben; sikeres hozzáférési ellenőrzéskor megújul. |
| `Config.PageSize` | `25` | Oldalméret; a szerver 5–100 közé korlátozza. |
| `Config.DebugAccess` | `false` | Részletesebb hozzáférési diagnosztika a szerverkonzolban. |
| `Config.Jobs` | — | Pontos jobnév, szolgálati kulcs, vezetői minimumrang és opcionális `label`. |
| `Config.Tablet` | `enabled = true` | Tabletmodell, animáció, csont, eltolás és forgatás. |
| `Config.Database` / `Config.QBDatabase` | — | ESX/QB adatbázistáblák és oszlopok; `enableVehicles` kapcsolja a járműkeresést. |

#### Jobok és rangok – teljes példa

```lua
Config.Jobs = {
    police = { service = 'police', bossGrade = 4 },
    ambulance = { service = 'ems', bossGrade = 4 },
    ems = { service = 'ems', bossGrade = 4 },
    mentos = { service = 'ems', bossGrade = 4 },
    fire = { service = 'fire', bossGrade = 4 },
}
```

A kulcs a tényleges `job.name`. Az `ambulance`, `ems` és `mentos` ugyanazt a mentős felületet használják, de külön nyilvántartásokkal. Csak a szervereden használt jobokat tartsd meg. A `bossGrade = 4` azt jelenti, hogy 4-es és magasabb rang vezető; a 0–3-as rangú tagok is beléphetnek az alapértelmezett közvetlen módban.

#### Tablet beállításai

```lua
Config.Tablet = {
    enabled = true,
    model = 'prop_cs_tablet',
    dictionary = 'amb@world_human_seat_wall_tablet@female@base',
    animation = 'base',
    bone = 28422,
    offset = { x = 0.0, y = -0.03, z = 0.0 },
    rotation = { x = 20.0, y = 0.0, z = 0.0 }
}
```

#### Adatbázis-leképezés

```lua
Config.Database = {
    users = 'users', identifier = 'identifier', firstName = 'firstname', lastName = 'lastname',
    birth = 'dateofbirth', job = 'job', grade = 'job_grade',
    vehicles = 'owned_vehicles', owner = 'owner', plate = 'plate', vehicle = 'vehicle',
    enableVehicles = true,
}

Config.QBDatabase = {
    users = 'players', identifier = 'citizenid', charinfo = 'charinfo', job = 'job',
    vehicles = 'player_vehicles', owner = 'citizenid', plate = 'plate', vehicle = 'vehicle',
    enableVehicles = true,
}
```

Az SQL tábla- és oszlopnevek csak betűt, számot és aláhúzást tartalmazhatnak. Az `enableVehicles = false` kikapcsolja az adott keretrendszer járműkeresését. Az MDT saját SQL-táblái: `bs_mdt_access`, `bs_mdt_records`, `bs_mdt_audit`, `bs_mdt_accounts`.

#### Saját értesítési rendszer

A `client/notify.lua` alapértelmezett adaptere:

```lua
function BSMDTNotify(message, kind)
    MDTFramework.notify(MDTTranslate(message), kind or 'info', 5000)
end
```

Saját notify esetén a függvényen belüli hívást cseréld a saját kliensoldali API-dra. A `MDTTranslate(message)` megtartja a kiválasztott nyelvet; a `kind` az értesítés típusa. A külső notify exportjának neve és paraméterei a saját scripted dokumentációjától függenek.

<a id="hu-04"></a>
### Dispatch / riasztási integráció

Mindhárom szolgálat riasztási nyilvántartása megtartja a kézi rögzítést, szerkesztést és archiválást. Nincs kötelező külső dispatch. Saját riasztási rendszer bekötéséhez az `integrations/dispatch.lua` fájlt módosítsd:

```lua
MDTDispatch.allowedResources['sajat_dispatch_resource'] = true
```

A példanevet cseréld a tényleges resource-névre. Kizárólag engedélyezett szerveroldali resource-ok hívhatják a bejövő exportokat. Ne készíts olyan ellenőrizetlen hálózati eventet, amely tetszőleges kliensadatot továbbít ezekre. Az export mindig a megadott pontos job nyilvántartásába ír; több job riasztásához külön hívás szükséges.

#### Bejövő szerveroldali exportok

```lua
local id, err = exports['blacksector_mdt']:CreateDispatchAlert('ambulance', {
    title = 'Beérkező riasztás',
    location = 'Helyszín neve',
    notes = 'A saját dispatch rendszer adatai',
    priority = 'high', -- low, normal (alapérték), high, critical
    unit = 'A-01' -- opcionális
})
if id then
    local success, statusError = exports['blacksector_mdt']:SetDispatchStatus('ambulance', id, 'responding')
end
```

- `CreateDispatchAlert(job, alert)` → az új MDT-irat számszerű ID-ja vagy `nil, hibakód`. Kötelező: `title` (max. 160 bájt), `location` (240), `notes` (8000). Opcionális: `unit` (240), `priority` a fenti négy angol API-kulcs egyikével. Kezdőállapot: `new`. A visszakapott ID-t tárold a saját dispatcherben, hogy később ugyanazt a riasztást módosíthasd; minden új create hívás új iratot hoz létre.
- `SetDispatchStatus(job, id, status)` → `true` vagy `false, hibakód`. Státuszkulcsok: `new` (Új), `responding` (Kivonulás), `onscene` (Helyszínen), `closed` (Lezárt). Csak a megadott job nem archivált riasztása módosítható.
- Hibakódok: `resource_not_allowed`, `invalid_job_or_alert`, `invalid_fields`, `not_found`, `database_error`. A külső módosítások a következő MDT-frissítéskor jelennek meg. Nincs folyamatos lekérdezés, automatikus GPS-jelölő vagy felugró értesítés; az azonnali riasztást a saját dispatch biztosíthatja.

#### Kimenő integráció (MDT → saját dispatch)

Az `integrations/dispatch.lua` fájl `MDTDispatch.onChange(action, alert)` függvényébe írd a saját dispatch exportjait/eventjeit. Az MDT kezelője által sikeresen mentett, módosított, archivált vagy visszaállított riasztások után fut le. Külső API-hívásnál nem fut le újra, hogy elkerüljük az automatikus visszacsatolást.

Műveletek: `created`, `updated`, `archived`, `restored`. Az `alert` tartalma: `id`, `job`, `service`; létrehozásnál és módosításnál ezen felül `title`, `status`, `location`, `priority`, `unit`, `notes`. A kimenő státuszok és prioritások stabil magyar adatbázisértékek: `Új`, `Kivonulás`, `Helyszínen`, `Lezárt`, illetve `Alacsony`, `Normál`, `Magas`, `Kritikus`. A saját adapterben alakíthatók át. Nem tartalmaz licenc- vagy karakterazonosítót. Az adapterhiba naplózásra kerül, de a már mentett MDT-iratot nem vonja vissza. A kimenő műveletet ne kösd vissza automatikusan a CreateDispatchAlert exportba.

<a id="hu-05"></a>
### BTK konfigurálása

Az `integrations/penal.lua` fájlban adható meg a saját RP büntető törvénykönyv. A kulcs a pontos rendőrségi jobnév; az érték a tételek listája. Az alábbi csak kitöltési sablon, nincs beépített fiktív vagy valódi jogszabály:

```lua
Config.PenalCode = {
    police = {
        {
            code = 'SAJAT_KOD',
            title = 'A tényállás címe',
            category = 'Saját kategória',
            fine = 0,
            jail = 0,
            notes = 'A szerver RP szabályzata',
            active = true
        }
    }
}
```

Resource-indításkor a rendszer job és egyedi paragrafuskód alapján beszúrja vagy szinkronizálja a tételeket. Csak eltérés esetén frissít; többszörös, már létező azonos kódnál konzolfigyelmeztetéssel kihagyja az adott kódot. Jobon belül minden kód legyen egyedi. Szöveghatárok: kód/kategória 240 bájt, cím 160, leírás 8000; bírság és börtönidő 0–100 000 000 közötti egész szám. `active = false`: hatályon kívül helyezés. Egy konfigurációs tétel törlése nem törli az adatbázisban lévő iratot és annak kapcsolatait. Archivált tétel archivált marad. Üres listánál csak kézi BTK-kezelés történik. A vezetői szerkesztés megmaradt, azonban az azonos kódú configos tételek következő restartkor ismét a config szerint szinkronizálódnak. Ne nevezd át a már használt paragrafuskódot, ha meg szeretnéd őrizni az irat ID-ját és kapcsolatait. A tételek szövege a megadott nyelven jelenik meg.

A **Büntetések** modul változatlan: a büntetés dokumentálható és BTK-tételhez kapcsolható, de nincs automatikus pénzlevonás, börtönbe helyezés vagy büntetésszámítás.

<a id="hu-06"></a>
### Nyilvános exportok és eventek

| Oldal | API | Funkció |
|---|---|---|
| Kliens | `exports['blacksector_mdt']:openMDT()` | Tablet megnyitása, szerveroldali job-, opcionális duty- és itemellenőrzéssel. Ox itemadat/slot esetén az inventory használati callbackjét követi. |
| Kliens | `exports['blacksector_mdt']:closeMDT()` | Tablet bezárása, NUI fókusz, animáció és prop eltávolítása. |
| Kliens | `TriggerEvent('blacksector_mdt:open')` | Helyi event a tablet megnyitására, ugyanazokkal az ellenőrzésekkel. |
| Szerver | `CreateDispatchAlert(job, alert)` | Külső riasztás létrehozása (engedélyezett resource-ok). |
| Szerver | `SetDispatchStatus(job, id, status)` | Riasztási státusz módosítása (engedélyezett resource-ok). |
| Szerveradapter | `MDTDispatch.onChange(action, alert)` | Kimenő riasztási integráció. |

A belső hálózati eventek, az RPC gateway, a jelszó- és tokenkezelő exportok nem nyilvános integrációs API-k. Ne tedd őket nyilvános parancsokká, és ne továbbíts rájuk ellenőrizetlen külső bemenetet.

#### Külső resource bekötése – kliens és manifest

Az MDT-t használó külső resource saját `fxmanifest.lua` fájljában megadható a függőség, ha az integráció kötelező. Az MDT belső manifestjét és védett Lua-fájljait ehhez nem kell módosítani.

```lua
dependency 'blacksector_mdt'
```

Kliensoldali példák (külön műveletek; ne hívd meg őket egymás után automatikusan):

```lua
-- Open via export
exports['blacksector_mdt']:openMDT()

-- Alternative local event (instead of the open export)
TriggerEvent('blacksector_mdt:open')

-- Close
exports['blacksector_mdt']:closeMDT()
```

A megnyitás aszinkron: a fenti kliens export nem ad vissza sikerességi logikai értéket. Nincs külön publikus bezárási event; a `closeMDT()` exportot használd. Nincs külön MDT-import Lua-fájl, amelyet a külső resource-ba be kellene tölteni. Az `@oxmysql/lib/MySQL.lua` importot az MDT saját manifestje kezeli; az adatbázis telepítése az `install/schema.sql` importálásával történik.

#### Dispatch API – állapot- és prioritáskulcsok

| API-kulcs | Kimenő adatbázisérték | Jelentés |
|---|---|---|
| `new` | `Új` | Új riasztás |
| `responding` | `Kivonulás` | Egység úton |
| `onscene` | `Helyszínen` | Egység a helyszínen |
| `closed` | `Lezárt` | Lezárt riasztás |
| `low` | `Alacsony` | Alacsony prioritás |
| `normal` | `Normál` | Alapértelmezett prioritás |
| `high` | `Magas` | Magas prioritás |
| `critical` | `Kritikus` | Kritikus prioritás |

#### Dispatch hibakódok

| Hibakód | Teendő |
|---|---|
| `resource_not_allowed` | Add meg a hívó resource pontos nevét az engedélylistában. |
| `invalid_job_or_alert` | Ellenőrizd a jobnevet és az alert tábla típusát. |
| `invalid_fields` | Ellenőrizd a kötelező mezőket, határértékeket, prioritást, ID-t vagy státuszkulcsot. |
| `not_found` | Az ID, job vagy az archiválási állapot nem megfelelő. |
| `database_error` | Ellenőrizd az oxmysql-t, az SQL-sémát és a szervernaplót. |

A saját dispatcher erőforrásának szerveroldali kódjából hívd a bejövő exportokat. A visszatérő MDT-irat ID-ját tárold a saját riasztásod mellett. A kimenő `MDTDispatch.onChange` adapterben a saját dispatch dokumentációjában szereplő API-t hívd; a resource nem tartalmaz univerzális harmadik féltől származó eventneveket.

<a id="hu-07"></a>
### Nyilvántartások, optimalizálás

A három szolgálat nyilvántartása a pontos jobnév szerint elkülönül. A személyi és járműadatlapokhoz iratok kapcsolhatók, az iratok egymásra is hivatkozhatnak. A jogosultságok ellenőrzöttek. License, tulajdonosi technikai ID és jelszóhash nem kerül a NUI-adatválaszba; a régi iratok kézzel beírt szabad szövegét az üzemeltetőnek külön ellenőriznie kell. A fiókjelszavak sózott scrypt-hashsel tárolódnak.

Nincs állandó MDT polling ciklus, automatikus SQL-frissítés vagy bezárt NUI-renderelés. A tablet betöltése és animációellenőrzése megnyitás után fut, bezáráskor a prop és fókusz megszűnik. Egy jobváltási/kijelentkezési esemény vagy korábban ütemezett egyszeri időtúllépés bezárt állapotban is lefuthat; már megkezdett adatbázisműveletet a NUI bezárása nem tud visszavonni. A dispatch explicit hívásokra működik, a BTK csak induláskor szinkronizál. `resmon 1` segítségével mérhető az élő teljesítmény; nem garantálunk mért 0.00 ms értéket.

<a id="hu-08"></a>
### Asset Escrow / Cfx.re kiadás

A ZIP a feltöltésre előkészített, még nem titkosított forrásresource. Az `fxmanifest.lua` `escrow_ignore` listáján csak a szerkeszthető Lua-fájlok szerepelnek: `config.lua`, a két locale, `client/notify.lua`, `integrations/dispatch.lua`, `integrations/penal.lua`, valamint a telepítési Lua-részletek. A kliens- és szerveroldali main.lua, illetve a többi futási Lua-fájl nincs kivételként megjelölve. A manifest önmagában nem titkosít. A Cfx.re Portalra assetként töltsd fel a ZIP-et, majd a feldolgozott assetet add a Tebex FiveM Asset csomagodhoz (ha ingyenes kiadást szeretnél, ingyenes csomagként). A nyers forrásról legyen privát mentésed.

A Cfx.re Asset Escrow jelenleg nem támogatja a NUI és a JavaScript titkosítását, ezért a HTML/CSS/JS és a `server/security.js` olvasható marad. A security.js hash- és tokenalgoritmust tartalmaz, nem beégetett titkokat. Az SQL, PNG, útmutató és licenc szintén normál fájlok. A manifest a nem támogatott fájlok módosítását nem tudja megakadályozni. A feldolgozott assetet kiadás előtt teszteld. A helyi Font Awesome Free SVG ikonok licence az `html/icons/LICENSE.txt` fájlban maradt.


<a id="hu-09"></a>
### Hibakeresés és ellenőrzés

| Jelenség | Ellenőrzés |
|---|---|
| Az MDT nem indul | `oxmysql`, a kiválasztott core és inventory indulási sorrendje; `Config.Framework`; szerverkonzol. |
| Az item nem nyitja meg | `Config.Item`, az inventory itemdefiníciója, resource-név és `Config.Inventory`. |
| A mentős vagy más job nem fér hozzá | A pontos jobnév szerepeljen a `Config.Jobs` táblában, helyes `service` értékkel. Futtasd a szerverkonzolban a `bsmdt_check <szerver-ID>` parancsot. |
| Fiókot kér a tablet | Ellenőrizd a `Config.RequireAccountLogin` értékét. Közvetlen belépéshez `false`. |
| Nem látszik a fióklétrehozó gomb | Ellenőrizd a tényleges numerikus rangot és a `bossGrade` értékét; a vezetői műveletek nem járnak automatikusan minden tagnak. |
| Nem jelenik meg egy modul | Ellenőrizd a tag egyedi fiókjogosultságait vagy a fiók nélküli alapengedélyeket. |
| Üres személy- vagy járműkereső | Ellenőrizd a megfelelő adatbázis-leképezést, a karakterazonosítók egyezését és az `enableVehicles` értékét. |
| Nem látszik a külső riasztás | Ellenőrizd az export visszatérési értékét, a pontos jobot, az engedélylistát; frissítsd a riasztáslistát az MDT-ben. |
| Nem jelenik meg a BTK | Ellenőrizd a jobkulcsot, a tételkódok egyediségét és a konzolfigyelmeztetéseket; indítsd újra az MDT-t. |

A konzolos diagnosztika példája (az `1` helyére a játékos aktuális szerver-ID-ja kerül):

```text
bsmdt_check 1
```

A kiírt `job`, `grade`, `configured`, `service`, `bossGrade`, `leader`, `item`, `dutyAllowed`, `canOpen` és `requireAccountLogin` mezők segítenek elkülöníteni a job-, rang-, item- és duty-hibákat. A `canOpen` nem jelenti automatikusan az összes modulhoz való hozzáférést.

<a id="hu-10"></a>
### Frissítés 2.4.1-ről

Készíts mentést a resource-ról és az adatbázisról, állítsd le az MDT-t, cseréld le a teljes resource mappát, majd a régi egyedi konfigurációs értékeket vezesd át az új configba. A 2.4.1-ről frissítve nincs szükség új SQL sémára; a négy meglévő MDT-tábla változatlan. Ne válts frameworköt külön ellenőrzött karakterhivatkozás-migráció nélkül. Indítsd újra az MDT-t. Kiadás előtt ellenőrizd élő ESX/QB szerveren a három jobot, legalacsonyabb és vezetői rangot, itemhasználatot, két nyelvet, fiókos módot, személy- és járműkeresőt, kapcsolódó iratokat, a dispatch exportokat, a BTK restart-szinkronját, a tablet bezárását és a RESMON-t. A keretrendszer-integráció az élő validálásig béta.

---

## English

[Requirements](#en-01) | [Installation](#en-02) | [Configuration and access](#en-03) | [Dispatch integration](#en-04) | [Penal code (BTK)](#en-05) | [Public API for external resources](#en-06) | [Records and performance](#en-07) | [Cfx.re Asset Escrow / publishing](#en-08) | [Troubleshooting and diagnostics](#en-09) | [Updating from v2.4.1](#en-10)

**FiveM · ESX Legacy / QBCore · HU / EN**

One resource with separate police, emergency medical service and fire department tablet interfaces. This is a beta release; test it on a development server before production use. QBCore support and the new integration APIs have been tested with simulated framework and database responses, not on a live FXServer.

<a id="en-01"></a>
### Requirements

- A current FiveM server artifact, ESX Legacy (`es_extended`) **or** QBCore (`qb-core`), and `oxmysql`.
- MySQL/MariaDB with JSON functions (`JSON_VALID`, `JSON_EXTRACT`, `JSON_CONTAINS`, `JSON_OBJECT`).
- Supported inventory: native ESX, qb-inventory, or ox_inventory where supported by your framework/version.
- Node.js runtime bundled with FiveM for the existing password hashing helper. No npm installation or external frontend network requests are required.

<a id="en-02"></a>
### Installation

1. Extract the `blacksector_mdt` folder into your resources directory. Keep the resource name unchanged because item definitions and example exports reference it.
2. Import `install/schema.sql` into the framework's database. It creates MDT tables without dropping existing data.
3. Set `Config.Framework = 'auto'`, `'esx'` or `'qb'` in `config.lua`. Auto mode requires exactly one supported core to be started. Use an explicit selection if both are started. Set `Config.Locale = 'en'` or `'hu'`.
4. Configure the exact job names and leadership grades in `Config.Jobs`. The service keys are `police`, `ems`, `fire`. Separate job names keep separate records, even if they share the same interface. `bossGrade` is a minimum numerical rank, not an ACE permission or a QB `isboss` flag.
5. Set the inventory and install its item definition (below). Copy the supplied `install/bs_mdt.png` into that inventory's image folder.
6. Start the selected framework and inventory before `blacksector_mdt`.

#### ESX Legacy

```cfg
ensure oxmysql
ensure es_extended
# If using ox_inventory, start its prerequisites and the inventory here.
ensure blacksector_mdt
```

- Native inventory: `Config.Inventory = 'esx'`. Use `install/esx_item.sql` if your ESX items table matches its columns; otherwise create the `bs_mdt` item according to your inventory. The usable item is automatically registered. Image path depends on the inventory UI.
- Standard database: `users.identifier`, `firstname`, `lastname`, `dateofbirth`, `job`, `job_grade`; `owned_vehicles.owner`, `plate`, `vehicle`. Edit `Config.Database` to match custom schemas. ESX character identifiers must match the database identifiers.

#### QBCore

```cfg
ensure oxmysql
ensure qb-core
ensure qb-inventory
ensure blacksector_mdt
```

- `Config.Framework = 'qb'`, `Config.Inventory = 'qb'` (or use auto). Merge the contents of `install/qb_item.lua` into the existing `QBShared.Items` table in `qb-core/shared/items.lua`. Do not replace the entire shared items file. Copy `install/bs_mdt.png` into `qb-inventory/html/images/`. Restart the affected resources so the item definition is loaded. The item is registered as usable by the MDT.
- Standard database: `players.citizenid`, JSON `players.charinfo` (`firstname`, `lastname`, `birthdate`) and JSON `players.job` (`name`, `grade.level`); `player_vehicles.citizenid`, `plate`, `vehicle` (spawn name). Edit `Config.QBDatabase` for renamed tables/columns. Different JSON formats require an adapter change; Qbox/QBX is not claimed as supported.
- QB rank is read from `job.grade.level`, job label from the configuration, duty from `job.onduty`. ESX and QB character IDs are server-only. Moving an existing ESX database to QB is **not** an automatic migration: character references, accounts and ownership must be mapped separately.

#### ox_inventory

Set `Config.Inventory = 'ox'`. Merge `install/ox_item.lua` into the existing items table in `ox_inventory/data/items.lua`. Copy `install/bs_mdt.png` into `ox_inventory/web/images/`. The `blacksector_mdt.openMDT` client export is used; the item is not consumed. Only use this option if the installed inventory supports your framework. Auto inventory selection chooses a started ox_inventory first, otherwise the native framework inventory. Start the necessary inventory resources before MDT.

If `Config.Item` changes, update the item name and inventory definitions accordingly.

<a id="en-03"></a>
### Configuration and access

- `Config.RequireAccountLogin = false` by default: every configured job and grade can open the MDT directly with the required item. `Config.DefaultMemberPermissions` defines access for members without a service account. Explicit account permissions take precedence.
- `Config.RequireAccountLogin = true`: optional username/password login for non-leaders. Leaders bypass login and can create service accounts and assign module permissions. Usernames: 3–40 ASCII letters, numbers, `.`, `_` or `-`; passwords: 8–128 bytes. Use in-game passwords only, never real account passwords.
- `Config.RequireItem`, `Config.RequireDuty`, `Config.LeaderBypassDuty`, `Config.AllowAuditDelete`, `Config.RevokeAccountOnJobChange`, `Config.Tablet`, `Config.SessionSeconds`, `Config.PageSize` and optional `Config.Command` are configurable. Duty checking is disabled by default. Leadership controls account management and audit deletion. The job and item are checked server-side for every request.
- `locale/hu.lua` and `locale/en.lua`: displayed texts and notifications. Keep translation keys unchanged. Player-entered reports, configured articles and custom job/rank names are not automatically translated.
- `client/notify.lua`: replace `BSMDTNotify`'s implementation with your own client notification export. The built-in adapter uses the selected framework.
- `bsmdt_check <server ID>`: server-console access diagnostic. `Config.DebugAccess` enables additional access-denial diagnostics. No character identifier or password is printed by the command.

#### Configuration reference

These defaults are from the v2.5.0 BETA `config.lua`. Restart the MDT resource after configuration changes.

| Setting | Default | Description |
|---|---|---|
| `Config.Framework` | `'auto'` | Framework: `auto`, `esx`, `qb`. |
| `Config.Inventory` | `'auto'` | Inventory: `auto`, `ox`, `esx`, `qb`; must match the framework. |
| `Config.Locale` | `'hu'` | UI and notification language: `hu` or `en`. |
| `Config.Item` | `'bs_mdt'` | Tablet inventory item name. |
| `Config.RequireItem` | `true` | Require the tablet item to use the MDT. |
| `Config.RequireDuty` | `false` | Check on-duty status. |
| `Config.LeaderBypassDuty` | `true` | Leaders can bypass the duty check. |
| `Config.RequireAccountLogin` | `false` | Direct access; `true` requires non-leader account login. |
| `Config.DefaultMemberPermissions` | `view = true`, `write = true`, `archive = false` | Default module permissions for members without an account. Writing and archiving also require view access. |
| `Config.MemberReadOnlyModules` | `penal`, `protocols` | Read-only modules for members without an account; person and vehicle lookup are also read-only. |
| `Config.AllowAuditDelete` | `true` | Allow leaders to delete audit history. |
| `Config.RevokeAccountOnJobChange` | `true` | Remove the previous service account and permissions on an actual job change. |
| `Config.Command` | `false` | Optional open command, e.g. `'mdt'`. Does not bypass access checks. |
| `Config.SessionSeconds` | `1800` | Session timeout in seconds; renewed on successful access validation. |
| `Config.PageSize` | `25` | Page size; clamped server-side to 5–100. |
| `Config.DebugAccess` | `false` | Additional access diagnostics in the server console. |
| `Config.Jobs` | — | Exact job name, service key, minimum leader grade and optional `label`. |
| `Config.Tablet` | `enabled = true` | Tablet model, animation, bone, offset and rotation. |
| `Config.Database` / `Config.QBDatabase` | — | ESX/QB database tables and columns; `enableVehicles` controls vehicle lookup. |

#### Jobs and ranks — complete example

```lua
Config.Jobs = {
    police = { service = 'police', bossGrade = 4 },
    ambulance = { service = 'ems', bossGrade = 4 },
    ems = { service = 'ems', bossGrade = 4 },
    mentos = { service = 'ems', bossGrade = 4 },
    fire = { service = 'fire', bossGrade = 4 },
}
```

The key is the actual `job.name`. `ambulance`, `ems` and `mentos` use the same EMS interface but separate records. Keep only the jobs used on your server. `bossGrade = 4` means grades 4 and above are leaders; grades 0–3 can still enter in default direct-access mode.

#### Tablet settings

```lua
Config.Tablet = {
    enabled = true,
    model = 'prop_cs_tablet',
    dictionary = 'amb@world_human_seat_wall_tablet@female@base',
    animation = 'base',
    bone = 28422,
    offset = { x = 0.0, y = -0.03, z = 0.0 },
    rotation = { x = 20.0, y = 0.0, z = 0.0 }
}
```

#### Database mapping

```lua
Config.Database = {
    users = 'users', identifier = 'identifier', firstName = 'firstname', lastName = 'lastname',
    birth = 'dateofbirth', job = 'job', grade = 'job_grade',
    vehicles = 'owned_vehicles', owner = 'owner', plate = 'plate', vehicle = 'vehicle',
    enableVehicles = true,
}

Config.QBDatabase = {
    users = 'players', identifier = 'citizenid', charinfo = 'charinfo', job = 'job',
    vehicles = 'player_vehicles', owner = 'citizenid', plate = 'plate', vehicle = 'vehicle',
    enableVehicles = true,
}
```

SQL table and column names may contain only letters, numbers and underscores. `enableVehicles = false` disables vehicle lookup for that framework. MDT tables: `bs_mdt_access`, `bs_mdt_records`, `bs_mdt_audit`, `bs_mdt_accounts`.

#### Custom notification system

Default adapter in `client/notify.lua`:

```lua
function BSMDTNotify(message, kind)
    MDTFramework.notify(MDTTranslate(message), kind or 'info', 5000)
end
```

To use a custom notification system, replace the call inside this function with your own client-side API. `MDTTranslate(message)` preserves the selected language; `kind` is the notification type. The external notification export name and parameters depend on your own resource documentation.

<a id="en-04"></a>
### Dispatch integration

The **Alerts** module works independently for all three services, with manual create/edit/archive as before. No specific third-party dispatch is required or installed. To connect an external dispatcher, edit `integrations/dispatch.lua`:

```lua
MDTDispatch.allowedResources['your_dispatch_resource'] = true
```

Replace the example resource name with the actual resource name. Only explicitly allowed **server resources** may use the inbound exports. Never create an unvalidated network event that forwards arbitrary client data to these exports. These APIs write to the specified exact configured job, not every job of a service. An integration targeting multiple jobs must call once per intended job.

#### Server exports (inbound)

```lua
local id, err = exports['blacksector_mdt']:CreateDispatchAlert('ambulance', {
    title = 'Incoming call',
    location = 'Street name',
    notes = 'Information from your dispatch system',
    priority = 'high', -- low, normal (default), high, critical
    unit = 'A-01' -- optional
})
if id then
    local success, statusError = exports['blacksector_mdt']:SetDispatchStatus('ambulance', id, 'responding')
end
```

- `CreateDispatchAlert(job, alert)` → numeric MDT record ID or `nil, errorCode`. Required strings: `title` (160 bytes max), `location` (240), `notes` (8000); optional `unit` (240); priority from the four English API keys above. Initial status is `new`. Save the returned MDT ID in your own dispatch integration to update the same record; repeated create calls create new alerts.
- `SetDispatchStatus(job, id, status)` → `true`, or `false, errorCode`. Status keys: `new`, `responding`, `onscene`, `closed`. The record must belong to that job, be an alert and not be archived.
- Errors include `resource_not_allowed`, `invalid_job_or_alert`, `invalid_fields`, `not_found`, `database_error`. External updates appear on the next MDT list/dashboard refresh; there is no polling, automatic GPS marker or pop-up notification. Use your own dispatch for realtime notifications if desired.

#### Outbound adapter (MDT → third-party dispatch)

Replace the body of `MDTDispatch.onChange(action, alert)` in `integrations/dispatch.lua` with calls to your own dispatch exports/events. It runs on successful operator-created/edited/archived/restored alerts, not on inbound API calls (avoids automatic feedback loops).

Actions: `created`, `updated`, `archived`, `restored`. Payload: `id`, `job`, `service`; create/update also include `title`, `status`, `location`, `priority`, `unit`, `notes`. Status/priority values in this outbound payload are the stable Hungarian database values: `Új`, `Kivonulás`, `Helyszínen`, `Lezárt` and `Alacsony`, `Normál`, `Magas`, `Kritikus`. Translate/map them in the adapter if needed. No player license or character ID is included. Adapter errors are logged without undoing the saved MDT record. Do not feed outgoing notifications back to the create export.

<a id="en-05"></a>
### Penal code (BTK)

`integrations/penal.lua` is the editable RP law catalog. Each key is the exact configured police job name, and the value is its list of articles. Example template (replace with your own RP rules; no real or fictional law is preloaded):

```lua
Config.PenalCode = {
    police = {
        {
            code = 'YOUR_CODE',
            title = 'Your article title',
            category = 'Your category',
            fine = 0,
            jail = 0,
            notes = 'Your RP rule text',
            active = true
        }
    }
}
```

On resource startup, valid configured entries are inserted or synchronized by job and unique article code. Matching records are updated only if values change; duplicate existing codes are skipped with a console warning. Codes must be unique within each job. Text limits: code/category 240 bytes, title 160, notes 8000. Fine and jail are integers between 0 and 100000000. `active = false` marks an entry as repealed. Removing a config entry does not delete the database record or its existing references. Archived entries remain archived. Leave the list empty to keep manual-only BTK operation. A leader can still edit the catalog in-game; config-matched content is synchronized again at restart. Keep the article code stable to preserve its ID and links. Configured article content is displayed as entered, regardless of UI language.

The **Penalties** module is unchanged: it records a penalty and can link to BTK records, but does not automatically charge money, jail a character or compute a sentence.

<a id="en-06"></a>
### Public API for external resources

| Side | API | Purpose |
|---|---|---|
| Client | `exports['blacksector_mdt']:openMDT()` | Open tablet; server validates job, duty if enabled and required item. With ox inventory item data/slot, follows the inventory's item-use callback. |
| Client | `exports['blacksector_mdt']:closeMDT()` | Close tablet, release NUI focus, animation and prop. |
| Client | `TriggerEvent('blacksector_mdt:open')` | Alternative local event to request tablet opening; same checks apply. |
| Server | `CreateDispatchAlert(job, alert)` | Create an alert (allowlisted server resources). |
| Server | `SetDispatchStatus(job, id, status)` | Change an existing alert's status (allowlisted server resources). |
| Server adapter | `MDTDispatch.onChange(action, alert)` | Outbound integration hook. |

Internal network events, RPC gateway and password/token helper exports are private implementation details, not integration APIs. Do not expose them as public commands or route external input to them.

#### Connecting an external resource — client and manifest

In the integrating resource’s own `fxmanifest.lua`, declare a dependency if the integration is required. There is no need to change the MDT manifest or protected Lua files.

```lua
dependency 'blacksector_mdt'
```

Client-side examples (independent actions; do not call them sequentially automatically):

```lua
-- Open via export
exports['blacksector_mdt']:openMDT()

-- Alternative local event (instead of the open export)
TriggerEvent('blacksector_mdt:open')

-- Close
exports['blacksector_mdt']:closeMDT()
```

Opening is asynchronous: the client open export does not return a success boolean. There is no separate public close event; use `closeMDT()`. No additional MDT Lua import is required in the integrating resource. The MDT manifest handles the `@oxmysql/lib/MySQL.lua` import; database installation uses `install/schema.sql`.

#### Dispatch API — status and priority keys

| API key | Outbound database value | Meaning |
|---|---|---|
| `new` | `Új` | New alert |
| `responding` | `Kivonulás` | Unit responding |
| `onscene` | `Helyszínen` | Unit on scene |
| `closed` | `Lezárt` | Closed alert |
| `low` | `Alacsony` | Low priority |
| `normal` | `Normál` | Default priority |
| `high` | `Magas` | High priority |
| `critical` | `Kritikus` | Critical priority |

#### Dispatch error codes

| Error code | Action |
|---|---|
| `resource_not_allowed` | Add the exact calling resource name to the allowlist. |
| `invalid_job_or_alert` | Check the job name and that alert is a table. |
| `invalid_fields` | Check required fields, limits, priority, ID or status key. |
| `not_found` | Check the ID, job or archive state. |
| `database_error` | Check oxmysql, the SQL schema and server logs. |

Call inbound exports from your dispatcher resource’s server-side code. Store the returned MDT record ID alongside your own alert. In the outbound `MDTDispatch.onChange` adapter, call the API documented by your dispatch provider; this resource does not define universal third-party event names.

<a id="en-07"></a>
### Records and performance

Police, EMS and fire records remain isolated by exact job. Person/vehicle profiles link to records; records can link to one another, with permissions checked in both directions. Character licenses, raw owner IDs and password hashes are not returned to the NUI. Legacy free-text records may contain identifiers entered manually and should be checked by the server operator. Service accounts use salted scrypt hashes.

No permanent MDT polling loops, automatic SQL refresh or closed-state NUI rendering. Tablet streaming and animation checking run only when opened; prop and focus are cleared on close. A job-change/logout event or pending one-shot timeout may still execute when closed; an already-started database operation cannot be cancelled by closing the UI. Dispatch uses explicit calls and BTK sync runs at startup only. `resmon 1` can measure actual client usage; no guaranteed measured 0.00 ms is claimed.

<a id="en-08"></a>
### Cfx.re Asset Escrow / publishing

The release ZIP contains the original, unencrypted resource, prepared for upload as an asset. `fxmanifest.lua` uses `escrow_ignore` for the editable Lua files only: `config.lua`, both locale files, `client/notify.lua`, `integrations/dispatch.lua`, `integrations/penal.lua` and installation Lua snippets. The client/server main Lua files and other runtime Lua files are not excluded. `escrow_ignore` does not encrypt anything by itself. After upload, download the processed asset and distribute it through your Tebex FiveM Asset package (free if intended). Keep a private backup of the source.

Cfx.re currently does not support NUI or JavaScript encryption in Asset Escrow. Thus HTML/CSS/JS and `server/security.js` remain readable; the latter contains hashing/token algorithms, not embedded secrets. SQL, PNG, documentation and license files are ordinary files. The manifest cannot prevent modification of unsupported file types. Test the processed asset before release. Local Font Awesome Free SVG icon license is retained in `html/icons/LICENSE.txt`.


<a id="en-09"></a>
### Troubleshooting and diagnostics

| Symptom | Check |
|---|---|
| MDT fails to start | `oxmysql`, selected core and inventory startup order; `Config.Framework`; server console. |
| Item does not open MDT | `Config.Item`, inventory item definition, resource name and `Config.Inventory`. |
| EMS or another job cannot access MDT | Ensure the exact job name is in `Config.Jobs` with the correct `service`. Run `bsmdt_check <server ID>` in the server console. |
| Tablet requests a service account | Check `Config.RequireAccountLogin`; set it to `false` for direct access. |
| Create account button is missing | Check the actual numeric grade and `bossGrade`; leader-only actions are not granted to every member. |
| A module is missing | Check explicit account permissions or defaults for members without an account. |
| Person or vehicle search is empty | Check database mapping, matching character identifiers and `enableVehicles`. |
| External alert is missing | Check the export return value, exact job and allowlist; refresh the alert list in the MDT. |
| Penal code is missing | Check the job key, unique article codes and console warnings; restart MDT. |

Example server-console diagnostic (replace `1` with the player's current server ID):

```text
bsmdt_check 1
```

The `job`, `grade`, `configured`, `service`, `bossGrade`, `leader`, `item`, `dutyAllowed`, `canOpen` and `requireAccountLogin` fields help distinguish job, rank, item and duty issues. `canOpen` does not automatically grant access to every module.

<a id="en-10"></a>
### Updating from v2.4.1

Back up the resource and database, stop MDT, replace the entire resource directory, then manually transfer your configuration values into the new config. No new SQL schema is required for v2.4.1 users; the four existing MDT tables remain unchanged. Keep your existing framework unless you have a separate, verified character-reference migration. Restart MDT. Before release, test real ESX/QB servers with each job, lowest/leader ranks, both languages, inventory usage, permissions, account mode, searches, linked records, dispatch APIs, penal restart synchronization, tablet close and RESMON. The optional ESX/QB framework integration remains beta until live validation.
