### @diffs false
### @hideIteration true

# Úkol 16: Jméno detektiva

```template
//
```

```ghost
player.onChat("jmeno", function () {
    let jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(243, -60, -5), EAST)
    player.execute("summon fireworks_rocket 248 -52 -3")
    player.execute("give @s compass")
})
```

## Úkol 16: Jméno detektiva @showdialog

**Valerian Drake:** Poslední dveře se ptají: Jak se jmenuje detektiv, který případ vyřešil? Mohl bych napsat VD, Valerian Drake. Ale tenhle případ jsi vyřešil ty.

Ulož do proměnné jmeno svoje dvě iniciály a vytiskni je ze zlata. K tomu ohňostroj a kompas na památku, ať vždycky najdeš cestu.

Stiskni C a naprogramuj to. Chatový příkaz: jmeno

## Krok 1 z 5

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **jmeno**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("jmeno", function () {
})
```

## Krok 2 z 5

Vytvoř proměnnou **jmeno** a ulož do ní textový blok se svými iniciálami. V nápovědě je **VD**, ty napiš svoje.

Obrázek programu: žárovka 💡

```blocks
player.onChat("jmeno", function () {
    let jmeno = "VD"
})
```

## Krok 3 z 5

„**Tiskni jmeno** z **Zlatý blok** na **svět 243 -60 -5** podél **východ**“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("jmeno", function () {
    let jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(243, -60, -5), EAST)
})
```

## Krok 4 z 5

Kategorie **Hráč**: „**vykonej**“ s textem **summon fireworks_rocket 248 -52 -3**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("jmeno", function () {
    let jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(243, -60, -5), EAST)
    player.execute("summon fireworks_rocket 248 -52 -3")
})
```

## Krok 5 z 5

Ještě jedno „**vykonej**“: **give @s compass**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("jmeno", function () {
    let jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(243, -60, -5), EAST)
    player.execute("summon fireworks_rocket 248 -52 -3")
    player.execute("give @s compass")
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("jmeno", function () {
    let jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(243, -60, -5), EAST)
    player.execute("summon fireworks_rocket 248 -52 -3")
    player.execute("give @s compass")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **jmeno**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zdi svítí tvoje iniciály, vybuchl ohňostroj a máš kompas. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
