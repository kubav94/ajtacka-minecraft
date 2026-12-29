### @diffs false
### @hideIteration true

# Úkol 4: Funkce na schody

```template
//
```

```ghost
function krok () {
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
}
player.onChat("krok", function () {
    for (let index = 0; index < 4; index++) {
        krok()
    }
})
```

## Úkol 4: Funkce na schody @showdialog

**Valerian Drake:** Chodba plná zatáček! Všimni si, že se pořád opakuje to samé: dva kroky vpřed, vlevo, krok a zase vpravo.

Psát to čtyřikrát by byla otrava. Napiš funkci krok, která to umí jednou. Pak ji čtyřikrát zavolej. Agent dojde na zlatou dlaždici.

Stiskni C a naprogramuj to. Chatový příkaz: krok

## Krok 1 z 4

Kategorie **Funkce**: **Vytvořit funkci…**, jméno **krok**, bez parametrů, **Hotovo**. Do ní dej „agente přesuň se **vpřed o 2**“ (kategorie **Agent**).

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
function krok () {
    agent.move(FORWARD, 2)
}
```

## Krok 2 z 4

Pod to tři bloky: „agente otoč se **vlevo**“, „agente přesuň se **vpřed o 1**“, „agente otoč se **vpravo**“.

Obrázek programu: žárovka 💡

```blocks
function krok () {
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
}
```

## Krok 3 z 4

Kategorie **Hráč**: „když je v chatu příkaz“ **krok**. Dovnitř dej z **Funkcí** „vykonej krok“.

Obrázek programu: žárovka 💡

```blocks
function krok () {
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
}
player.onChat("krok", function () {
    krok()
})
```

## Krok 4 z 4

Obal „vykonej krok“ smyčkou „opakuj **4** krát“ z kategorie **Smyčky**.

Obrázek programu: žárovka 💡

```blocks
function krok () {
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
}
player.onChat("krok", function () {
    for (let index = 0; index < 4; index++) {
        krok()
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
function krok () {
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
}
player.onChat("krok", function () {
    for (let index = 0; index < 4; index++) {
        krok()
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **krok**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlaté dlaždici.

Agent se spletl? Promluv si s postavou (Valerian Drake) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici vlevo.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
