### @diffs false
### @hideIteration true

# Úkol 22: Krabice na chodbě

```template
//
```

```ghost
player.onChat("uklid", function () {
    for (let index = 0; index < 9; index++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
})
```

## Úkol 22: Krabice na chodbě @showdialog

**Valerian Drake:** Důkazy musíme dostat ven, ale stěhováci zatarasili chodbu. Mezi regály stojí balíky, někde jeden, jinde žádný.

Agent udělá devět kroků. Před každým se podívá, jestli mu něco stojí v cestě. Když ano, odklidí to. Potom jde dál, až na zlatou dlaždici.

Stiskni C a naprogramuj to. Chatový příkaz: uklid

## Krok 1 z 4

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **uklid**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("uklid", function () {
})
```

## Krok 2 z 4

Ze **Smyček** vlož „opakuj“ a napiš **9 krát**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("uklid", function () {
    for (let index = 0; index < 9; index++) {
    }
})
```

## Krok 3 z 4

Do cyklu „když“ a do podmínky z kategorie **Agent** „agente rozpoznej **blok vpřed**“. Dovnitř dej „agente znič **vpřed**“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("uklid", function () {
    for (let index = 0; index < 9; index++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
    }
})
```

## Krok 4 z 4

Pod „když“ (ne do něj, ale pořád v cyklu) dej „agente přesuň se **vpřed o 1**“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("uklid", function () {
    for (let index = 0; index < 9; index++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("uklid", function () {
    for (let index = 0; index < 9; index++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **uklid**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Chodba je volná a Agent stojí na zlaté dlaždici.

Agent se spletl? Promluv si s postavou (Valerian Drake) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici na začátku chodby.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
