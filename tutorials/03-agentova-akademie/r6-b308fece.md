### @diffs false
### @hideIteration true

# Úkol 7: Ohrada

```template
//
```

```ghost
player.onChat("ohrada", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 4; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.turn(RIGHT_TURN)
    }
})
```

## Úkol 7: Ohrada @showdialog

**Sofie:** Před garážemi se bude parkovat, a proto potřebujeme ohradu: čtverec 4 × 4 z prken. Strana ohrady jsou 4 kroky se značkou, rohů jsou 4. To je cyklus v cyklu.

Agent stojí v rohu ohrady. Pro každou ze 4 stran: 4× vpřed a položit prkno, pak otoč vpravo. Chatový příkaz: ohrada

## Krok 1 z 4

Vlož „když je v chatu příkaz“ s textem ohrada a nastav prkna do slotu 1.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("ohrada", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
})
```

## Krok 2 z 4

Přidej „opakuj 4 krát“ a do něj druhý „opakuj 4 krát“ (zatím prázdný).

Obrázek programu: žárovka 💡

```blocks
player.onChat("ohrada", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 4; index++) {
        }
    }
})
```

## Krok 3 z 4

Do vnitřního cyklu „vpřed o 1“ a „umísti dolů“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("ohrada", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 4; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
    }
})
```

## Krok 4 z 4

Do vnějšího (pod vnitřní) přidej „otoč se vpravo“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("ohrada", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 4; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.turn(RIGHT_TURN)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("ohrada", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 4; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.turn(RIGHT_TURN)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ohrada**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Prkna tvoří čtverec 5 × 5 dlaždic. Staví se v růžovém rámečku na zemi.

Agent se spletl? Promluv si s postavou (Sofie) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
