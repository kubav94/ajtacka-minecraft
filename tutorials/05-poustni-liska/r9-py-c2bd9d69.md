### @diffs false
### @hideIteration true

# Úkol 10: Světelná past

```template
#
```

```ghost
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
    for index in range(len(vysky)):
        sloup(148 + index, vysky[index])
    player.execute("summon fireworks_rocket 151 -53 -4")
    player.execute("title @a title Sfinga dostala odpověď")
    player.execute("give @s clock")
player.on_chat("past", on_chat)
```

## Úkol 10: Světelná past @showdialog

**Valerian Drake:** Pan Nobody míří na nádvoří k zadnímu východu. Policisté jsou připravení, jen musí vidět, kudy běží. A Nobody se bojí světla.

Postav světelnou pyramidu ze sedmi sloupů. Výšky jsou 1, 2, 3, 4, 3, 2, 1 a na každém sloupu svítí Mořská lucerna. Pak vypusť ohňostroj, pošli všem kódovou větu „Sfinga dostala odpověď“, tedy plán splněn, a vezmi si hodiny, ať víme přesný čas.

Stiskni C a naprogramuj to. Chatový příkaz: past

## Krok 1 z 9

Začni psát program:

- `def sloup(x, vyska):` – vlastní funkce sloup, dostane: x, vyska

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def sloup(x, vyska):
    pass
```

## Krok 2 z 9

Doplň do programu:

- `blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
```

## Krok 3 z 9

Doplň do programu:

- `blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
```

## Krok 4 z 9

Doplň do programu:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `vysky = [1, 2, 3, 4, 3, 2, 1]` – seznam vysky; první položka má číslo 0
- `player.on_chat("past", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu past

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
player.on_chat("past", on_chat)
```

## Krok 5 z 9

Doplň do programu:

- `for index in range(len(vysky)):` – zopakuje odsazené řádky len(vysky)×

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
    for index in range(len(vysky)):
        pass
player.on_chat("past", on_chat)
```

## Krok 6 z 9

Doplň do programu:

- `sloup(148 + index, vysky[index])` – zavolá funkci sloup

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
    for index in range(len(vysky)):
        sloup(148 + index, vysky[index])
player.on_chat("past", on_chat)
```

## Krok 7 z 9

Doplň do programu:

- `player.execute("summon fireworks_rocket 151 -53 -4")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
    for index in range(len(vysky)):
        sloup(148 + index, vysky[index])
    player.execute("summon fireworks_rocket 151 -53 -4")
player.on_chat("past", on_chat)
```

## Krok 8 z 9

Doplň do programu:

- `player.execute("title @a title Sfinga dostala odpověď")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
    for index in range(len(vysky)):
        sloup(148 + index, vysky[index])
    player.execute("summon fireworks_rocket 151 -53 -4")
    player.execute("title @a title Sfinga dostala odpověď")
player.on_chat("past", on_chat)
```

## Krok 9 z 9

Doplň do programu:

- `player.execute("give @s clock")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
    for index in range(len(vysky)):
        sloup(148 + index, vysky[index])
    player.execute("summon fireworks_rocket 151 -53 -4")
    player.execute("title @a title Sfinga dostala odpověď")
    player.execute("give @s clock")
player.on_chat("past", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def sloup(x, vyska):
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))

def on_chat():
    vysky = [1, 2, 3, 4, 3, 2, 1]
    for index in range(len(vysky)):
        sloup(148 + index, vysky[index])
    player.execute("summon fireworks_rocket 151 -53 -4")
    player.execute("title @a title Sfinga dostala odpověď")
    player.execute("give @s clock")
player.on_chat("past", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **past**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí světelná pyramida ze sedmi sloupů, na každém svítí lucerna, vybuchl ohňostroj a v inventáři máš hodiny. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
