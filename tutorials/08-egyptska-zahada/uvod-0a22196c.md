### @diffs false
### @hideIteration true

# Úkol 1: Kufr do Káhiry

```template
//
```

```ghost
player.onChat("kufr", function () {
    let dny = 4
    let trenky = dny + 1
    let fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.Replace)
    blocks.fill(BLUE_CONCRETE, world(4, -60, -2), world(3 + fusekle, -60, -2), FillOperation.Replace)
})
```

## Úkol 1: Kufr do Káhiry @showdialog

**Valerian Drake:** Jsem v hotelu v Káhiře a mám divný pocit, že jsem si sbalil málo prádla. Zůstanu tu 4 dny.

Na každý den potřebuju jedny trenky a k tomu jedny navíc. Fusekle beru po kusech, na každý den dvě. Nech to spočítat program a vylož všechno do dvou řad: trenky z bílé vlny, fusekle z modrého betonu.

Stiskni C a naprogramuj to. Chatový příkaz: kufr

## Krok 1 z 6

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **kufr**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("kufr", function () {
})
```

## Krok 2 z 6

Kategorie **Proměnné**: vytvoř proměnnou **dny** a nastav ji na **4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kufr", function () {
    let dny = 4
})
```

## Krok 3 z 6

Vytvoř proměnnou **trenky** a nastav ji na výpočet z kategorie **Matematika**: **dny + 1**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kufr", function () {
    let dny = 4
    let trenky = dny + 1
})
```

## Krok 4 z 6

Vytvoř proměnnou **fusekle** a nastav ji na **dny × 2**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kufr", function () {
    let dny = 4
    let trenky = dny + 1
    let fusekle = dny * 2
})
```

## Krok 5 z 6

Kategorie **Bloky**: vlož „vyplň“, vyber **Bílá vlna**. Obě pozice vyměň za blok **svět** z kategorie **Pozice**: od **4 -60 -4** do **3 + trenky, -60, -4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kufr", function () {
    let dny = 4
    let trenky = dny + 1
    let fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.Replace)
})
```

## Krok 6 z 6

Druhé „vyplň“ s blokem **Modrý beton**: od **4 -60 -2** do **3 + fusekle, -60, -2**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kufr", function () {
    let dny = 4
    let trenky = dny + 1
    let fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.Replace)
    blocks.fill(BLUE_CONCRETE, world(4, -60, -2), world(3 + fusekle, -60, -2), FillOperation.Replace)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("kufr", function () {
    let dny = 4
    let trenky = dny + 1
    let fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.Replace)
    blocks.fill(BLUE_CONCRETE, world(4, -60, -2), world(3 + fusekle, -60, -2), FillOperation.Replace)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **kufr**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Leží tu 5 bílých a 8 modrých bloků. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
