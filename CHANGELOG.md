# Changelog

Přehled všech změn v Sir Shakes: Till The Last Drop.
Nejnovější záznamy jsou nahoře.

## 2026-12-25

### Přidáno

- **NPC v noci nosí torchku.** Ve 22:00 ji vytáhnou a v 6:00 zase schovají, čas se bere z `DayNightCycle`.
- `TorchArmMask` (Avatar Mask) a nový layer `Torch` v Animator Controlleru NPC, takže animace torchky ovlivňuje jen jednu ruku a chůze i běh fungují dál.
- `NPCAnimationLink`: nová pole `torch`, `torchLayerName`, `nightStartHour`, `nightEndHour` a `torchBlendSpeed`.
- `NPCAnimationLink`: nová metoda `UpdateTorch()`, která zapíná objekt torchky a plynule mění váhu layeru. NPC bez přiřazené torchky ruku nezvedá.

### Změněno

- **Strážný používá dva různé NavMeshe.** Při hlídkování (`Patrolling`) chodí po navmeshi pro agent type `Villager` jako ostatní NPC, ve stavech `GoingToPlayer`, `Confronting` a `Attacking` po navmeshi `Guard`.
- `GuardNPC`: nová pole `patrolAgentType` a `chaseAgentType` (nastavitelná v Inspectoru).
- `GuardNPC`: nová metoda `UpdateNavMeshType()`, volaná v `Update()`, přepíná `agent.agentTypeID` podle stavu. Přepne jen tehdy, když je do 1 m od strážného cílový navmesh.
- `GuardNPC`: nová metoda `GetAgentTypeID()`, která podle názvu najde ID agent type.
- `GuardNPC.FinishRespawn()`: před zapnutím agenta se nastaví chase agent type, `Update()` ho pak přepne na hlídkovací.

### Poznámky

- Názvy v Inspectoru musí přesně odpovídat názvům ve `Window > AI > Navigation > Agents`.
- Oba navmeshe musí být upečené a waypointy strážného musí ležet na navmeshi `Villager`.
- `respawnPoint` musí ležet na navmeshi `Guard`.
- Torchka musí být child kosti dlaně a přiřazená v poli `Torch` na každém NPC.
- U světel torchek je kvůli výkonu vhodné nastavit `Shadow Type` na `No Shadows`.

## 2026-11-27

### Opraveno

- **Dva strážní konfrontující hráče naráz zasekli dialog.** Když po hráči běželi dva strážní a první ho dohnal, otevřel se dialog. Jakmile dorazil druhý, spustil svůj dialog přes ten první, přepsal se `aktualniNPC` v `DialogSystemJSON` a první strážný zůstal viset. Dialog pak nereagoval a strážný nechodil za hráčem.

### Změněno

- `GuardNPC`: nová statická proměnná `s_activeConfronter` (zámek konfrontace sdílený mezi všemi strážnými) a `IsAnyGuardConfronting`. Konfrontuje vždy ten strážný, který hráče dohoní první.
- `GuardNPC.Update()` (stav `GoingToPlayer`): pokud už hráče konfrontuje jiný strážný, tenhle to vzdá a vrátí se na hlídku. Kontrola běží průběžně během pronásledování a znovu při doběhnutí.
- `GuardNPC`: nová metoda `GiveUpAndReturnToPatrol()` (reset stavu, rychlosti a cesty k waypointu, plus `nextGreetingTime`, aby strážný hráče hned nezdravil).
- `GuardNPC`: nová metoda `ReleaseConfrontLock()`, volaná v `PlayerPaid()`, `StartAttacking()`, `Respawn()`, `FinishRespawn()` a `OnDisable()`, aby zámek nikdy nezůstal viset.

### Poznámky

- `ReceiveReport()` zůstává beze změny. Druhý strážný se tedy stále rozběhne za hráčem a vzdá se, až když první strážný zámek získá (dojde k hráči).
- Až bude přidáno, že se po odmítnutí zaplatit rozběhnou oba strážní, stačí v `PlayerRefusedToPay()` zavolat `StartAttacking()` i na ostatní strážné ve stavu `Patrolling` nebo `GoingToPlayer`. Zámek se uvolňuje už v `StartAttacking()`.
- Pokud je v Unity vypnutý *Reload Domain* (Enter Play Mode Options), statická proměnná přežije restart hry. Pojistkou je `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]` metoda, která zámek vynuluje.

## 2026-10-30

### Přidáno

- **Trading systém**: obchodování s NPC za groše.
  - **`MerchantNPC`**: komponenta na NPC se seznamem zboží (`stock`, prefaby ve scéně), volitelnými násobiteli `buyMultiplier` / `sellMultiplier` (výchozí 1.0 a 0.5) a vlastním pozdravem `greetingDialogID`.
  - **`TradeManager`**: singleton, který řeší otevření obchodu, výběr itemů, examine, koupi, prodej a UI panelu.
  - **Obchodní panel**: vlevo inventář hráče, vpravo zboží obchodníka, nahoře počet grošů a jméno obchodníka. Používá stávající prefab slotu.
  - **Vlastní examine panel pro obchod**: oddělený od examine panelu v inventáři, ukazuje popis, staty, váhu a cenu vybraného itemu.
  - **Koupě**: plná cena, kontrola grošů, notifikace při nedostatku peněz.
  - **Prodej**: obchodník vykoupí item za polovinu ceny a nabízí ho dál za plnou cenu.
  - **Ovládání**: klik vybere item, **F** examine, **držení E** koupí nebo prodá 1 kus, **Shift** při dokončení celý stack, **Q / ESC** zavře obchod.
- Nová dialogová akce **`trade`**: tlačítko v dialogu otevře obchod (viz ukázka `merchant_greeting` v JSONu).
- Logy s prefixem `[TRADE]` pro otevření, koupi, prodej a nedostatek peněz.

### Změněno

- `InventoryManager.CanItemsStack()` je nově `public` (používá ho obchodník při slučování stacků).
- `InventorySlotUI`: nový delegát `onTradeClick`, kterým `TradeManager` zachytává kliky na sloty. `OnDrop` má ochranu proti `manager == null`.
- `DialogSystemJSON.VykonatMoznost()`: nová větev pro akci `trade` (zavře dialog a otevře obchod).
- `QuestNPC.InteractWithNPC()`: NPC s `MerchantNPC` bez aktivního questu použije vlastní pozdrav místo `obecny_pozdrav`.
- `UIGlobalManager`: `ForceCloseAll()` zavírá i obchod (ESC) a `RequestExclusiveOpen()` blokuje během obchodu otevření inventáře a mapy.
- Text akce v obchodu zkrácen na formát `Buy: 50 gr.` / `Sell: 25 gr.`.

### Poznámky

- Prodejní cena se zaokrouhluje dolů, takže item s cenou 1 se prodá za 0.
- Nasazené itemy se v levém panelu nezobrazují, nejdou tedy prodat.
- Při koupi se Shiftem se množství omezí na to, co si hráč může dovolit.
- Examine ukazuje základní cenu itemu, ne přepočtenou. Při `buyMultiplier` 1.0 je to totéž.
- Zákaz prodeje klíčů a quest itemů je odložený na později.

## 2026-10-29

### Přidáno

- Nový item **Visored Helmet**: těžší helma s hledím, víc armoru (15) i charismatu (+4)
  než Iron Helmet.
- Nový item **Militia Sword**: průměrný meč lepší než Bartender's sword (damage 22 místo 15).
- Nový item **Knight's Longsword**: nejsilnější zbraň ve hře (damage 35), nejdražší item (200 zl.).
- Model obchodu (domu): upravený model pro přidání do scény.
- `Eye Height` a `Target Height` v `NPCVisionDetector`, `AIScript` a `GuardNPC`: nastavitelná
  výška očí NPC a bodu na hráči, kam NPC míří.
- `PlayerStats.regenDelayAfterHit`: prodleva regenerace zdraví po zásahu (výchozí 7 s).

### Změněno

- **NavMesh Surface** přestavěn od nuly (nový bake).
- **Dohled NPC**: výšky byly natvrdo (1.0 a 1.5) a neodpovídaly velikosti postav, NPC
  mířil hráči na břicho. Paprsek teď jde z očí NPC na hruď hráče, takže hráč schovaný
  za nízkou překážkou zůstane nepozorovaný.
- `NPCVisionDetector.OnDrawGizmosSelected()`: gizmo ukazuje výšku očí (žlutá kulička),
  cílový bod na hráči (oranžová kulička) a paprsek mezi nimi (šedý, červený při zpozorování).
- `PlayerStats`: regenerace zdraví začne až `regenDelayAfterHit` sekund po posledním zásahu
  (`TakeDamage()`). Dřív se hráč léčil hned, takže souboje se strážnými nebyly napínavé.
  Další zásah odpočet vynuluje.

### Poznámky

- **Jak mají fungovat colidery zbraní:** každá zbraň má vlastní collider na samostatném
  prázdném objektu (child zbraně). Ten objekt nese komponenty `MeleeHitbox` a `DamageCollider`.
  `MeleeHitbox` určuje, že právě tento collider na špičce zbraně ubírá životy, a
  `DamageCollider` ho označuje jako collider, který se nesmí vypínat. Collider musí mít
  zapnuté `Is Trigger`, jinak se `OnTriggerEnter` nezavolá a zbraň neudělí damage
  (Militia Sword původně damage nedával právě kvůli tomu).
- **Nastavení dohledu** (měřítko světa, kde má postava přes 7 jednotek):
  - `Eye Height` (na NPC) = **6.4**, měřeno od pivotu NPC (na nohou).
  - `Target Height` (na hráči) = **2.5** (hruď). Hráč má pivot uprostřed těla. Hodnota 3.7
    (hlava) hráče netrefovala, protože kapsle je nahoře úzká. Níž = hráč je vidět i za
    nižšími překážkami.
  - `View Distance` = **25**, `View Angle` = **140** (výchozí 5 až 7 bylo pro menší měřítko).
- Hodnoty dohledu se nastavují **zvlášť** v každé komponentě: `NPCVisionDetector` (krádež,
  svědci), `AIScript` (pozdravy a questy) a `GuardNPC` (strážní). Při změně je potřeba
  upravit všechny tři.
- **Krádež řeší `NPCVisionDetector`.** NPC, který má hráče načapat při krádeži, musí mít
  tuhle komponentu. Strážní mají vlastní dohled v `GuardNPC`.
- `Obstacle Mask` na `NPCVisionDetector` se nepoužívá, paprsek jde přes všechny vrstvy.
- U nové postavy změřit výšku těla (spodek a vršek od pivotu) a podle toho zvolit `Eye Height`.
- Rychlost regenerace určuje `Health Regen Rate` v Inspectoru na `PlayerStats`.

## 2026-10-27

### Přidáno

- Nový item **Egg** (volské oko): lehká svačina s lepším léčením než jablko (hlad 10, HP 6).
- Nový item **Beef Slab**: nejsytější jídlo ve hře (hlad 35, HP 12), levnější než by odpovídalo síle.
- `AIScript`: nové pole `Otacet Se Na Hrace`. Když je odškrtnuté, NPC se nepootočí na hráče při pozdravu nebo oznámení questu, ale při rozhovoru přes `E` se otočí normálně.

### Změněno

- `AIScript.StartTalking()`: `lookAtTarget` se nastavuje jen při zapnutém `Otacet Se Na Hrace`. `ForceStartTalking()` (rozhovor) zůstává beze změny.

### Opraveno

- Barman se otáčel na hráče, který jen prošel kolem. Uložená "původní rotace" se pak při rozhovoru brala už z otočeného stavu, takže se po dialogu nevrátil správně.

### Poznámky

- U barmana je potřeba v Inspectoru odškrtnout `Otacet Se Na Hrace`. Výchozí hodnota je zapnuto, takže ostatní NPC se chovají jako dřív.

## 2026-10-25

### Přidáno
- **`ITEMS.md`**: přehled všech itemů ve hře (zbraně, brnění, jídlo a pití, ostatní).
- Nový item **Mead** (medovina), nahrazuje Mysterious Potion.
- Nový item **Kombucha**: snižuje hladinu alkoholu (záporná hodnota v `Item Data`),
  slouží k vystřízlivění.
- Nový item **Cheap Wine**: levné a slabší víno (+15 alkoholu), nejslabší alkohol ve hře.
- Vtipné popisky u všech itemů.

### Změněno
- **Přebalancování itemů** (realističtější hodnoty hladu, HP, alkoholu, váhy a ceny).
  - Jídlo doplňuje méně, pivo a medovina mají reálný obsah alkoholu.
  - Zbraně a brnění jsou lehčí, helma dává menší bonus charismatu.
  - Cena klíčů snížena na 1.
- Mysterious Potion přejmenován na Mead (jméno i Item Type ID).
- `ItemData.Use()`: alkohol se nově aplikuje i při záporné hodnotě (`alcoholValue != 0`),
  dřív se záporná hodnota ignorovala a item se nespotřeboval.
- `PlayerStats.Drink()`: hladina alkoholu je nově ohraničena na 0 až 100 (`Mathf.Clamp`).
- `InventoryManager.OpenExamine()`: v popisu se zobrazí i záporný alkohol (např. `Alcohol: -15%`).

### Opraveno
- Ukradené předměty (kategorie `Steal`) v inventáři nezobrazovaly ikonky hladu a HP.
  - `InventorySlotUI.SetItem()` nově čte `categoryAfterPickup`.
  - `InventoryManager.PickupItem()` a `ExecuteTransfer()` při přesunu do inventáře
    přepíšou `category` na `categoryAfterPickup`.

## 2026-10-24

### Přidáno
- **Indikátor cravingu (abstaku)**: nová UI ikonka se sliderem, který se
  zobrazí, když ti dochází alkohol.
  - Alkohol 20 → 10: slider se plní oranžově (varování).
  - Alkohol 10 → 0: slider se plní znovu od nuly červeně (kritické).
- **Skript `LockOwner`**: umožňuje NPC držet ID klíče, aniž by bylo witness
  (využito pro barmana).
- `StealableBag` má teď dvě pole majitele: `Lock Owner` (jen ID klíče)
  a `Witness NPC` (ID klíče + hlásí krádež strážím).

### Změněno
- Stav cravingu (`Abstak`) nově začíná pod 10 alkoholu místo pod 25.
  Hranice se nastavují přes `abstakCriticalLimit` / `abstakWarningLimit`
  (už žádné natvrdo napsané hodnoty v `DetermineDrunkState`).
- Ubírání zdraví při cravingu je mnohem mírnější: roste podle hloubky
  cravingu a má vlastní `abstakHealthDrainRate`, místo drsné rychlosti
  z hladu a spánku. `DrainHealth` teď přijímá rychlost jako parametr.
- `LootBagManager` bere lock ID klíče buď z `Lock Owner`, nebo z `Witness NPC`.

### Opraveno
- Předměty vzaté z bedny nešlo equipnout (chyběl `OriginalScaleStore`).
  Komponenta se teď zajišťuje v `InventoryManager.PickupItem`,
  `InventoryManager.ExecuteTransfer` a `Chest.Start`, vždy před přesunem
  pod nového rodiče.

### Poznámky
- `WitnessNPC` si drží vlastní pole `lockID`.
- Po přejmenování polí majitele na `StealableBag` je potřeba znovu přiřadit
  majitele u bagů ve scéně.
