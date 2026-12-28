### @diffs false
### @hideIteration true

# Úkol 12: Čtyři obálky

```template
#
```

```ghost
def on_chat():
    vysky = [4, 1, 3, 2]
    for i in range(3):
        for pozice in range(3):
            if vysky[pozice] > vysky[pozice + 1]:
                schovej = vysky[pozice]
                vysky[pozice] = vysky[pozice + 1]
                vysky[pozice + 1] = schovej
    for misto in range(4):
        blocks.fill(BLOCK_OF_QUARTZ, world(181 + misto * 2, -60, -4), world(181 + misto * 2, -61 + vysky[misto], -4), FillOperation.REPLACE)
player.on_chat("obalky", on_chat)
```

## Úkol 12: Čtyři obálky @showdialog

**Caitlyn McKee:** Tatínkova kancelář… Na stole leží čtyři obálky: KÁHIRA, LONDÝN, HARVARD a NYC. Jsou rozházené a mají různou tloušťku: 4, 1, 3 a 2.

Seřaď je od nejtenčí po nejtlustší. Porovnej vždycky dvě sousední. Když je levá větší, prohoď je. Po třech kolech je hotovo.

Stiskni C a naprogramuj to. Chatový příkaz: obalky

## Krok 1 z 7

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("obalky", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu obalky

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("obalky", on_chat)
```

## Krok 2 z 7

Doplň do programu:

- `vysky = [4, 1, 3, 2]` – seznam vysky; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vysky = [4, 1, 3, 2]
player.on_chat("obalky", on_chat)
```

## Krok 3 z 7

Doplň do programu:

- `for i in range(3):` – zopakuje odsazené řádky 3×
- `for pozice in range(3):` – zopakuje odsazené řádky 3×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vysky = [4, 1, 3, 2]
    for i in range(3):
        for pozice in range(3):
            pass
player.on_chat("obalky", on_chat)
```

## Krok 4 z 7

Doplň do programu:

- `if vysky[pozice] > vysky[pozice + 1]:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vysky = [4, 1, 3, 2]
    for i in range(3):
        for pozice in range(3):
            if vysky[pozice] > vysky[pozice + 1]:
                pass
player.on_chat("obalky", on_chat)
```

## Krok 5 z 7

Doplň do programu:

- `schovej = vysky[pozice]` – výsledek se uloží do proměnné schovej
- `vysky[pozice] = vysky[pozice + 1]` – do seznamu vysky se na místo pozice uloží nová hodnota

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vysky = [4, 1, 3, 2]
    for i in range(3):
        for pozice in range(3):
            if vysky[pozice] > vysky[pozice + 1]:
                schovej = vysky[pozice]
                vysky[pozice] = vysky[pozice + 1]
player.on_chat("obalky", on_chat)
```

## Krok 6 z 7

Doplň do programu:

- `vysky[pozice + 1] = schovej` – do seznamu vysky se na místo pozice + 1 uloží nová hodnota

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vysky = [4, 1, 3, 2]
    for i in range(3):
        for pozice in range(3):
            if vysky[pozice] > vysky[pozice + 1]:
                schovej = vysky[pozice]
                vysky[pozice] = vysky[pozice + 1]
                vysky[pozice + 1] = schovej
player.on_chat("obalky", on_chat)
```

## Krok 7 z 7

Doplň do programu:

- `for misto in range(4):` – zopakuje odsazené řádky 4×, misto je postupně 0 až 3
- `blocks.fill(BLOCK_OF_QUARTZ, world(181 + misto * 2, -60, -4), world(181 + misto * 2, -61 + vysky[misto], -4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vysky = [4, 1, 3, 2]
    for i in range(3):
        for pozice in range(3):
            if vysky[pozice] > vysky[pozice + 1]:
                schovej = vysky[pozice]
                vysky[pozice] = vysky[pozice + 1]
                vysky[pozice + 1] = schovej
    for misto in range(4):
        blocks.fill(BLOCK_OF_QUARTZ, world(181 + misto * 2, -60, -4), world(181 + misto * 2, -61 + vysky[misto], -4), FillOperation.REPLACE)
player.on_chat("obalky", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    vysky = [4, 1, 3, 2]
    for i in range(3):
        for pozice in range(3):
            if vysky[pozice] > vysky[pozice + 1]:
                schovej = vysky[pozice]
                vysky[pozice] = vysky[pozice + 1]
                vysky[pozice + 1] = schovej
    for misto in range(4):
        blocks.fill(BLOCK_OF_QUARTZ, world(181 + misto * 2, -60, -4), world(181 + misto * 2, -61 + vysky[misto], -4), FillOperation.REPLACE)
player.on_chat("obalky", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **obalky**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Čtyři sloupce stoupají jako schody: 1, 2, 3, 4. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Caitlyn McKee) vyber „Zkontroluj můj úkol“.
