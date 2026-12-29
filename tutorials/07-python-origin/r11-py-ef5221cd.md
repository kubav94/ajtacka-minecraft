### @diffs false
### @hideIteration true

# Úkol 12: Slova z pěti písmen

```template
#
```

```ghost
def on_chat():
    slova = ["dum", "klice", "kod", "sifra", "brasna", "kniha"]
    for index in range(6):
        slovo = slova[index]
        if len(slovo) == 5:
            blocks.place(GOLD_BLOCK, world(180 + index, -60, -4))
player.on_chat("slova", on_chat)
```

## Úkol 12: Slova z pěti písmen @showdialog

**Valerian Drake:** Text ze stránky jsme rozdělili na jednotlivá slova. Víme, že heslo má přesně pět písmen. Všechna ostatní slova můžeme vynechat.

Projdi seznam slov. U každého zjisti, jak je dlouhé, a když má pět písmen, polož na jeho místo zlatý blok.

Stiskni C a naprogramuj to. Chatový příkaz: slova

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("slova", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu slova

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("slova", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `slova = ["dum", "klice", "kod", "sifra", "brasna", "kniha"]` – seznam slova; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    slova = ["dum", "klice", "kod", "sifra", "brasna", "kniha"]
player.on_chat("slova", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `for index in range(6):` – zopakuje odsazené řádky 6×, index je postupně 0 až 5
- `slovo = slova[index]` – výsledek se uloží do proměnné slovo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    slova = ["dum", "klice", "kod", "sifra", "brasna", "kniha"]
    for index in range(6):
        slovo = slova[index]
player.on_chat("slova", on_chat)
```

## Krok 4 z 5

Doplň do programu:

- `if len(slovo) == 5:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    slova = ["dum", "klice", "kod", "sifra", "brasna", "kniha"]
    for index in range(6):
        slovo = slova[index]
        if len(slovo) == 5:
            pass
player.on_chat("slova", on_chat)
```

## Krok 5 z 5

Doplň do programu:

- `blocks.place(GOLD_BLOCK, world(180 + index, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    slova = ["dum", "klice", "kod", "sifra", "brasna", "kniha"]
    for index in range(6):
        slovo = slova[index]
        if len(slovo) == 5:
            blocks.place(GOLD_BLOCK, world(180 + index, -60, -4))
player.on_chat("slova", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    slova = ["dum", "klice", "kod", "sifra", "brasna", "kniha"]
    for index in range(6):
        slovo = slova[index]
        if len(slovo) == 5:
            blocks.place(GOLD_BLOCK, world(180 + index, -60, -4))
player.on_chat("slova", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **slova**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zlaté bloky leží na druhém, čtvrtém a šestém místě. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
