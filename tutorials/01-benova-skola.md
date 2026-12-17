# Benova škola kódu

### @explicitHints true

## Benova škola kódu @showdialog

Ben podepsal se Sofií smlouvu o sedmi lekcích. Dneska je učí v Minecraftu.
Každá místnost je jedna lekce. Promluv si s postavou (klikni na ni pravým tlačítkem myši).

Tenhle tutoriál tě provede všemi lekcemi mapy. Na každou lekci je místnost ve světě. Kroky čti tady, program skládej vlevo a zkoušej ho ve hře.

## Lekce 1: Přivolej Agenta @showdialog

**Ben:** Ahoj! Já jsem Ben. Sofie podepsala smlouvu: sedm lekcí programování. Lekce 1: Agent. To je malý robot, který dělá přesně to, co mu napíšeš do programu. Nic víc, nic míň.

Stiskni C, vyber MakeCode a nový projekt. Napiš program, který na chatový příkaz „pojd“ přivolá Agenta k tobě. Pak si stoupni na zlatou desku vpravo, otevři chat (T) a napiš: pojd

## Lekce 1 · krok 1

Stiskni klávesu C. Otevře se Code Builder. Vyber MakeCode a klikni na Nový projekt (New Project).

## Lekce 1 · krok 2

Z kategorie Player přetáhni blok „on chat command“. Do okénka napiš pojd (bez háčků a mezer).

## Lekce 1 · krok 3

Z kategorie Agent vlož dovnitř blok „agent teleport to player“.

```blocks
player.onChat("pojd", function () {
    agent.teleportToPlayer()
})
```

## Lekce 1 · krok 4

Klikni na zelené tlačítko ▶ vpravo dole. Code Builder se zavře.

## Lekce 1 · krok 5

Stoupni si na zlatou desku, stiskni T a napiš pojd. Agent se objeví u tebe.

## Lekce 1 · hotovo?

Ve hře napiš do chatu **pojd**. Agent stojí na zlaté desce nebo hned vedle ní. Ben to pozná sám a otevře dveře.

Když dveře zůstanou zavřené, promluv si s postavou a klikni na „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.

## Lekce 2: Gymnastická sestava @showdialog

**Sofie:** Ben říká, že algoritmus je jako gymnastická sestava: přesné kroky v přesném pořadí. Tak jsem Agentovi jednu sestavila!

Agent začne na modré dlaždici (18, -60, 0) otočený na východ. Musí dojít na zelenou dlaždici za knihovnou: 6 kroků dopředu, otočit doleva, 4 kroky, otočit doprava, 4 kroky. Chatový příkaz: sestava

## Lekce 2 · krok 1

Nový projekt v Code Builderu, blok „on chat command“ s textem sestava.

## Lekce 2 · krok 2

Dovnitř „agent teleport to world“ a vyplň X = 18, Y = -60, Z = 0, směr east (východ).

## Lekce 2 · krok 3

Přidej „agent move forward by 6“, „agent turn left“, „agent move forward by 4“, „agent turn right“, „agent move forward by 4“.

```blocks
player.onChat("sestava", function () {
    agent.teleport(world(18, -60, 0), EAST)
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Lekce 2 · krok 4

Spusť ▶ a napiš do chatu sestava. Sleduj Agenta.

## Lekce 2 · hotovo?

Ve hře napiš do chatu **sestava**. Agent stojí přesně na zelené dlaždici.

Když dveře zůstanou zavřené, promluv si s postavou a klikni na „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.

## Lekce 3: Krabička s medvídky @showdialog

**Ben:** Proměnná je jako krabička. Napíšeš na ni jméno a dáš do ní číslo, třeba počet gumových medvídků. Když se číslo změní, krabička zůstane stejná.

Schoval jsem dvě stopy. Ulož si do proměnných x = 40, y = -60, z = -3 a polož na to místo REDSTONE BLOCK. Druhá stopa je o 4 bloky dál na jih: zvětši z o 4 a polož druhý blok. Chatový příkaz: stopa

## Lekce 3 · krok 1

Ve Variables vytvoř proměnné x, y, z.

## Lekce 3 · krok 2

Do „on chat command stopa“ vlož: set x to 40, set y to -60, set z to -3.

## Lekce 3 · krok 3

Přidej „place REDSTONE BLOCK at world(x, y, z)“. Do souřadnic přetáhni proměnné, ne čísla.

## Lekce 3 · krok 4

Přidej „change z by 4“ a znovu stejný blok „place“.

```blocks
player.onChat("stopa", function () {
    let x = 40
    let y = -60
    let z = -3
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
    z = z + 4
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
})
```

## Lekce 3 · krok 5

Spusť ▶ a napiš stopa. Na bílých dlaždicích se objeví dva červené bloky.

## Lekce 3 · hotovo?

Ve hře napiš do chatu **stopa**. Na obou bílých dlaždicích stojí blok rudy (REDSTONE BLOCK).

Když dveře zůstanou zavřené, promluv si s postavou a klikni na „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.

## Lekce 4: Most přes potok @showdialog

**Ben:** Programátorský vtip: učitel dal žákovi za trest napsat stokrát „Nebudu vyrušovat“. Programátor napíše jednou: opakuj 100×. To je cyklus.

Přes potok vede most z 11 prken. Agent začne na modré dlaždici (50, -60, 0) otočený na východ. V cyklu 11× udělá krok dopředu a položí prkno pod sebe. Nezapomeň mu dát prkna do inventáře! Chatový příkaz: most

## Lekce 4 · krok 1

„on chat command most“ a v něm „agent teleport to world (50, -60, 0) facing east“.

## Lekce 4 · krok 2

„agent set block or item“: vyber PLANKS OAK, count 64, slot 1.

## Lekce 4 · krok 3

Z kategorie Loops přidej „repeat 11 times“.

## Lekce 4 · krok 4

Do cyklu vlož „agent move forward by 1“ a „agent place down“.

```blocks
player.onChat("most", function () {
    agent.teleport(world(50, -60, 0), EAST)
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 11; index++) {
        agent.move(FORWARD, 1)
        agent.place(DOWN)
    }
})
```

## Lekce 4 · krok 5

Spusť ▶, napiš most a přejdi po mostě na druhý břeh.

## Lekce 4 · hotovo?

Ve hře napiš do chatu **most**. Přes celý potok vede řada bloků (11 kusů) v ose dveří.

Když dveře zůstanou zavřené, promluv si s postavou a klikni na „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.

## Lekce 5: Pravé a falešné stopy @showdialog

**Sofie:** Detektiv nesmí brát všechno. Strejda říká: „Stačí se pořádně dívat.“

V řadě je 10 dlaždic. Zlaté jsou pravé stopy, železné jsou falešné. Agent projde řadu od modré dlaždice (66, -60, 0) na východ. Na každém kroku se podívá pod sebe. JE-LI tam zlato, stopu sebere (zničí blok). Železo nechá být! Chatový příkaz: stopy

## Lekce 5 · krok 1

„on chat command stopy“, v něm teleport Agenta na (66, -60, 0) facing east.

## Lekce 5 · krok 2

„repeat 10 times“ a v něm „agent move forward by 1“.

## Lekce 5 · krok 3

Pod krok vlož z Logic blok „if … then“.

## Lekce 5 · krok 4

Do podmínky dej „agent inspect block down = GOLD BLOCK“ (porovnání najdeš v Logic).

```blocks
player.onChat("stopy", function () {
    agent.teleport(world(66, -60, 0), EAST)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Lekce 5 · krok 5

Dovnitř „if“ vlož „agent destroy down“. Spusť ▶ a napiš stopy.

## Lekce 5 · hotovo?

Ve hře napiš do chatu **stopy**. Všechny zlaté dlaždice zmizely a všech 5 železných zůstalo.

Když dveře zůstanou zavřené, promluv si s postavou a klikni na „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.

## Lekce 6: Tři majáky @showdialog

**Ben:** Poslední lekce. Na modré dlaždice potřebujeme tři stejné majáky, každý jsou tři SEA LANTERN nad sebou.

Mohl bys napsat třikrát to samé. Programátor si ale napíše vlastní funkci „majak“ s parametry x a z a pak ji jen třikrát zavolá: majak(84, -4), majak(88, 4), majak(92, -4). Funkce vyplní sloupec od výšky -60 do -58. Chatový příkaz: majaky

## Lekce 6 · krok 1

Functions → Make a Function → jméno majak, přidej parametry Number: x a z.

## Lekce 6 · krok 2

Do funkce vlož „fill with SEA LANTERN from world(x, -60, z) to world(x, -58, z)“.

## Lekce 6 · krok 3

Do „on chat command majaky“ vlož třikrát „call majak“ s čísly (84, -4), (88, 4), (92, -4).

```blocks
function majak (x: number, z: number) {
    blocks.fill(SEA_LANTERN, world(x, -60, z), world(x, -58, z), FillOperation.Replace)
}
player.onChat("majaky", function () {
    majak(84, -4)
    majak(88, 4)
    majak(92, -4)
})
```

## Lekce 6 · krok 4

Spusť ▶ a napiš majaky.

## Lekce 6 · hotovo?

Ve hře napiš do chatu **majaky**. Na všech třech modrých dlaždicích stojí sloupec ze tří bloků.

Když dveře zůstanou zavřené, promluv si s postavou a klikni na „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.

## Smlouva splněna @showdialog

Naučil ses: chatový příkaz, sekvenci, proměnné, cyklus, podmínku a vlastní funkci.
