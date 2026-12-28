### @diffs true
### @hideIteration true

# Úkol 16: Zkouška: tři věže

```template
//
```

```ghost
player.onChat("vyzkousej", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    let vyska = 1
    for (let index = 0; index < 3; index++) {
        for (let index = 0; index < vyska; index++) {
            agent.place(DOWN)
            agent.move(UP, 1)
        }
        agent.move(FORWARD, 3)
        agent.move(DOWN, vyska)
        vyska += 1
    }
})
```

## Úkol 16: Zkouška: tři věže @showdialog

**Valerian Drake:** Valerian Drake. Tři vzorky, tři stojany: výška prvního 1, druhého 2, třetího 3. Mezi nimi vždycky 3 kroky. Až Agent postaví věž, popojde vpřed o 3, sestoupí a udělá další, o 1 vyšší.

Dvojice cyklů a proměnná vyska, která roste. Chatový příkaz: vyzkousej

## Krok 1 z 4 @showdialog

Vlož „když je v chatu příkaz“ s textem vyzkousej, nastav prkna, popojdi vpřed o 3 a vytvoř vyska = 1.

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("vyzkousej", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    let vyska = 1
})
```

## Krok 2 z 4 @showdialog

Přidej „opakuj 3 krát“ a do něj „opakuj vyska krát“ s „umísti dolů“ a „přesuň se nahoru o 1“.

```blocks
player.onChat("vyzkousej", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    let vyska = 1
    for (let index = 0; index < 3; index++) {
        for (let index = 0; index < vyska; index++) {
            agent.place(DOWN)
            agent.move(UP, 1)
        }
    }
})
```

## Krok 3 z 4 @showdialog

Pod vnitřní cyklus „vpřed o 3“ a „přesuň se dolů o vyska“.

```blocks
player.onChat("vyzkousej", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    let vyska = 1
    for (let index = 0; index < 3; index++) {
        for (let index = 0; index < vyska; index++) {
            agent.place(DOWN)
            agent.move(UP, 1)
        }
        agent.move(FORWARD, 3)
        agent.move(DOWN, vyska)
    }
})
```

## Krok 4 z 4 @showdialog

Nakonec „změň vyska o 1“.

```blocks
player.onChat("vyzkousej", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    let vyska = 1
    for (let index = 0; index < 3; index++) {
        for (let index = 0; index < vyska; index++) {
            agent.place(DOWN)
            agent.move(UP, 1)
        }
        agent.move(FORWARD, 3)
        agent.move(DOWN, vyska)
        vyska += 1
    }
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("vyzkousej", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    let vyska = 1
    for (let index = 0; index < 3; index++) {
        for (let index = 0; index < vyska; index++) {
            agent.place(DOWN)
            agent.move(UP, 1)
        }
        agent.move(FORWARD, 3)
        agent.move(DOWN, vyska)
        vyska += 1
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **vyzkousej**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí tři věže o výškách 1, 2 a 3.

Agent se spletl? Promluv si s postavou (Valerian Drake) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
