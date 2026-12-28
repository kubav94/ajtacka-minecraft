### @diffs false
### @hideIteration true

# Úkol 6: Schránky

```template
//
```

```ghost
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
            agent.place(UP)
        }
    }
})
```

## Úkol 6: Schránky @showdialog

**Sofie:** Chodba domu č. 37. Řada schránek: dole na každé dlaždice, oranžová znamená nálepku s liškou. Nad ní je cedulka se jménem (bílý křemen), nebo nic.

Fox je samotář. Jeho schránka má liščí nálepku A ZÁROVEŇ žádnou cedulku. Agent proletí podél 12 schránek a jen na té pravé položí nad sebe zelený blok. Pozor, nálepku s liškou mají i jiní. Chatový příkaz: schranky

## Krok 1 z 6

Kategorie **Hráč**: „když je v chatu příkaz“, napiš **schranky**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("schranky", function () {
})
```

## Krok 2 z 6

Kategorie **Agent**: „agente nastav blok nebo položku“: **Světle zelený beton**, **64**, slot **1**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
})
```

## Krok 3 z 6

Kategorie **Smyčky**: **opakuj 12 krát** a do něj **agente přesuň se vpřed o 1**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 4 z 6

Pod krok (pořád v cyklu) dej z **Logiky** „když … tak“. Podmínka: porovnání „=“, vlevo **agente zkontroluj blok dolů** (Agent), vpravo blok **Oranžový beton** (Bloky).

Obrázek programu: žárovka 💡

```blocks
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE) {
        }
    }
})
```

## Krok 5 z 6

Celé porovnání vlož do bloku **a zároveň** (Logika) jako levou stranu. Vpravo druhé porovnání: **agente zkontroluj blok nahoru = Vzduch**. Schránka 18 je ta s oranžovou pod sebou a prázdným místem nad sebou.

Obrázek programu: žárovka 💡

```blocks
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
        }
    }
})
```

## Krok 6 z 6

Do „když“ vlož **agente umísti nahoru**. Agent označí schránku zeleně.

Obrázek programu: žárovka 💡

```blocks
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
            agent.place(UP)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
            agent.place(UP)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **schranky**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zelený blok svítí jen nad schránkou číslo 18. Staví se v růžovém rámečku na zemi.

Agent se spletl? Promluv si s postavou (Sofie) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici na začátku řady schránek.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
