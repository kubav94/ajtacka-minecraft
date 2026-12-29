### @diffs false
### @hideIteration true

# Úkol 1: Pokoj bez oken

```template
//
```

```ghost
player.onChat("cas", function () {
    player.execute("time set 5500")
    player.execute("give @s clock")
})
```

## Úkol 1: Pokoj bez oken @showdialog

**Valerian Drake:** Konečně někdo! Probudil jsem se tady a hlava mi třeští. Pokoj nemá okna a dveře jsou zamčené. Mám jen hodinky a diktafon.

Neznámý hlas chce čtyřmístný kód. Čísla jsou prý všude kolem. A taky říkal, ať zkontroluju, kolik je hodin. Hodinky se ale zastavily. Nastav čas a podej mi je, stačí na to dva hotové příkazy.

Stiskni C a naprogramuj to. Chatový příkaz: cas

## Krok 1 z 3

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **cas**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("cas", function () {
})
```

## Krok 2 z 3

Kategorie **Hráč**: dovnitř dej blok „**vykonej**“ a napiš do něj **time set 5500**. To je 11 hodin a 30 minut.

Obrázek programu: žárovka 💡

```blocks
player.onChat("cas", function () {
    player.execute("time set 5500")
})
```

## Krok 3 z 3

Pod něj druhý blok „**vykonej**“ s textem **give @s clock**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("cas", function () {
    player.execute("time set 5500")
    player.execute("give @s clock")
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("cas", function () {
    player.execute("time set 5500")
    player.execute("give @s clock")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **cas**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V inventáři máš hodinky.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
