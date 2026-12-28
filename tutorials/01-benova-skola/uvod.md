### @diffs false
### @hideIteration true

# Lekce 1: Přivolej Agenta

```template
//
```

```ghost
player.onChat("pojd", function () {
    agent.teleportToPlayer()
})
```

## Lekce 1: Přivolej Agenta @showdialog

**Ben:** Ahoj! Já jsem Ben. Sofie podepsala smlouvu: sedm lekcí programování. Lekce 1: Agent. To je malý robot, který dělá přesně to, co mu napíšeš do programu. Nic víc, nic míň.

Stiskni C: otevře se Code Builder s návodem k téhle lekci. Napiš program, který na chatový příkaz „pojd“ přivolá Agenta k tobě. Pak si stoupni na zlatou desku vpravo, otevři chat (T) a napiš: pojd

## Krok 1 z 2

Z kategorie Hráč přetáhni blok „když je v chatu příkaz“. Do okénka napiš pojd (bez háčků a mezer).

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("pojd", function () {
})
```

## Krok 2 z 2

Z kategorie Agent vlož dovnitř blok „agente teleportuj se k hráči“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pojd", function () {
    agent.teleportToPlayer()
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("pojd", function () {
    agent.teleportToPlayer()
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pojd**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlaté desce nebo hned vedle ní. Ben to pozná sám a otevře dveře.

Agent se spletl? Promluv si s postavou (Ben) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici vedle Bena.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
