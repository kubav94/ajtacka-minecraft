### @diffs false
### @hideIteration true

# Úkol 15: Věž podle proměnné

```template
//
```

```ghost
player.onChat("vez", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    let vyska = 3
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
})
```

## Úkol 15: Věž podle proměnné @showdialog

**Ben:** Mikroskop potřebuje stativ: věž z prken. Její výška je v proměnné vyska = 3. Když ji zvětšíš, stačí změnit číslo.

Agent popojde o 1 vpřed, nastaví vyska = 3, a pak opakuje: umísti dolů, přesuň se nahoru o 1. Stojí-li nahoře na věži, je hotovo. Chatový příkaz: vez

## Krok 1 z 3

Vlož „když je v chatu příkaz“ s textem vez. Nastav prkna, vpřed o 1 a proměnnou vyska = 3.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("vez", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    let vyska = 3
})
```

## Krok 2 z 3

Přidej „opakuj vyska krát“ (proměnná místo čísla).

Obrázek programu: žárovka 💡

```blocks
player.onChat("vez", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    let vyska = 3
    for (let index = 0; index < vyska; index++) {
    }
})
```

## Krok 3 z 3

Do cyklu „umísti dolů“ a „přesuň se nahoru o 1“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("vez", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    let vyska = 3
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("vez", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 1)
    let vyska = 3
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **vez**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí věž o výšce 3 a Agent je nahoře. Staví se v růžovém rámečku na zemi.

Agent se spletl? Promluv si s postavou (Ben) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
