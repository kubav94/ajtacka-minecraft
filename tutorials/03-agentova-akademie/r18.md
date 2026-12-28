### @diffs true
### @hideIteration true

# Úkol 19: Dvě ohrady

```template
//
```

```ghost
function ohrada (strana: number) {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < strana; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.turn(RIGHT_TURN)
    }
}
player.onChat("ohrady", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    ohrada(3)
    agent.move(FORWARD, 6)
    ohrada(5)
})
```

## Úkol 19: Dvě ohrady @showdialog

**Sofie:** Dvě ohrady pro stroje: malá o straně 3 a velká o straně 5. Stejný postup, jen jiná velikost. Funkce ohrada(strana) ti ji postaví jakkoli velkou.

Funkce ohrada(strana): 4× (strana× vpřed o 1 a umísti dolů, pak otoč vpravo). Postav malou, přesuň se vpřed o 6 a postav velkou (5). Chatový příkaz: ohrady

## Krok 1 z 3 @showdialog

Z Funkcí vytvoř funkci ohrada s číslem strana.

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
function ohrada (strana: number) {
}
```

## Krok 2 z 3 @showdialog

Do funkce „opakuj 4 krát“ a do něj „opakuj strana krát“ s „vpřed o 1“ a „umísti dolů“, pak „otoč se vpravo“.

```blocks
function ohrada (strana: number) {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < strana; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.turn(RIGHT_TURN)
    }
}
```

## Krok 3 z 3 @showdialog

Vlož „když je v chatu příkaz“ s textem ohrady: prkna, „ohrada 3“, „vpřed o 6“, „ohrada 5“.

```blocks
function ohrada (strana: number) {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < strana; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.turn(RIGHT_TURN)
    }
}
player.onChat("ohrady", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    ohrada(3)
    agent.move(FORWARD, 6)
    ohrada(5)
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
function ohrada (strana: number) {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < strana; index++) {
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        }
        agent.turn(RIGHT_TURN)
    }
}
player.onChat("ohrady", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    ohrada(3)
    agent.move(FORWARD, 6)
    ohrada(5)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ohrady**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Malá i velká ohrada jsou hotové.

Agent se spletl? Promluv si s postavou (Sofie) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
