### @diffs true
### @hideIteration true

# Úkol 2: Tma v Benově pracovně

```template
//
```

```ghost
player.onChat("svetlo", function () {
    player.execute("effect @s night_vision 600 0 true")
    player.execute("give @s spyglass")
    player.execute("tp @s 18 -57 -6")
})
```

## Úkol 2: Tma v Benově pracovně @showdialog

**Ben:** Vypadly pojistky a v pracovně je tma. Já už mám od Immortala fotku, kterou Fox94 kdysi poslal. Visí na protější zdi a je na ní kus jeho okna.

Ve tmě ani z dálky ji neuvidíš. Pomůžou ti příkazy hry: zapni si noční vidění, vezmi si dalekohled a přenes se na balkon. Rukama tam nevylezeš. Chatový příkaz: svetlo

## Krok 1 z 4 @showdialog

Kategorie **Hráč**: „když je v chatu příkaz“, do okénka napiš **svetlo**.

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("svetlo", function () {
})
```

## Krok 2 z 4 @showdialog

Kategorie **Hráč**, úplně dole: blok **vykonej**. Vlož ho do chatu a do okénka napiš přesně: **effect @s night_vision 600 0 true**. @s jsi ty, 600 je počet sekund.

```blocks
player.onChat("svetlo", function () {
    player.execute("effect @s night_vision 600 0 true")
})
```

## Krok 3 z 4 @showdialog

Pod něj druhé **vykonej** (Duplikovat): **give @s spyglass**. Dostaneš dalekohled.

```blocks
player.onChat("svetlo", function () {
    player.execute("effect @s night_vision 600 0 true")
    player.execute("give @s spyglass")
})
```

## Krok 4 z 4 @showdialog

Třetí **vykonej**: **tp @s 18 -57 -6**. Přenese tě na balkon.

```blocks
player.onChat("svetlo", function () {
    player.execute("effect @s night_vision 600 0 true")
    player.execute("give @s spyglass")
    player.execute("tp @s 18 -57 -6")
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("svetlo", function () {
    player.execute("effect @s night_vision 600 0 true")
    player.execute("give @s spyglass")
    player.execute("tp @s 18 -57 -6")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **svetlo**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojíš na balkoně, vidíš ve tmě a v ruce máš dalekohled. Na fotce na zdi jsou barvy liščího plakátu.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
