### @diffs false
### @hideIteration true

# Úkol 1: Rozbitý nápis

```template
//
```

```ghost
player.onChat("napis", function () {
    let text = "OK"
    blocks.print(text, GOLD_BLOCK, world(3, -60, -5), EAST)
})
```

## Úkol 1: Rozbitý nápis @showdialog

**Ben:** Vítej u pohovoru do detektivní kanceláře! Právě jsi slyšel, jak Valerian uvízl v zamčeném pokoji. Než tě za ním pustíme, musíš umět základy.

Tady na zdi má svítit OK, ale nesvítí. Někdo v programu zapomněl uvozovky. Ulož text OK do proměnné a vytiskni ho ze zlata.

Stiskni C a naprogramuj to. Chatový příkaz: napis

## Krok 1 z 3

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **napis**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("napis", function () {
})
```

## Krok 2 z 3

Kategorie **Proměnné**: „Vytvořit proměnnou…“ **text**. Vlož „nastav **text** na“ a do něj textový blok (kategorie **Pokročilé → Text**) s písmeny **OK**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("napis", function () {
    let text = "OK"
})
```

## Krok 3 z 3

Kategorie **Bloky**: „**tiskni** … z … na … podél“. Dej do něj proměnnou **text**, **Zlatý blok**, blok **svět 3 -60 -5** a směr **východ**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("napis", function () {
    let text = "OK"
    blocks.print(text, GOLD_BLOCK, world(3, -60, -5), EAST)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("napis", function () {
    let text = "OK"
    blocks.print(text, GOLD_BLOCK, world(3, -60, -5), EAST)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **napis**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zdi svítí zlatý nápis OK. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
