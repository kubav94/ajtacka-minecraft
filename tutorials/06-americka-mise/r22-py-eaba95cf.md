### @diffs false
### @hideIteration true

# Úkol 23: Balíček pro FBI

```template
#
```

```ghost
def on_chat():
    for index in range(3):
        blocks.fill(GLASS, world(355 + index * 4, -60, -6), world(357 + index * 4, -58, -4), FillOperation.HOLLOW)
        blocks.place(GOLD_BLOCK, world(356 + index * 4, -59, -5))
player.on_chat("balicek", on_chat)
```

## Úkol 23: Balíček pro FBI @showdialog

**Frank Leary:** Leary. Přijel jsem osobně. Pro FBI potřebuju tři důkazy, každý ve vlastní průhledné krabici: sešit, dopis a snímek obrazovky od Mary.

Krabice je skleněná kostka 3 × 3 × 3 a musí být dutá, aby se do ní důkaz vešel. Doprostřed každé patří zlatý blok.

Stiskni C a naprogramuj to. Chatový příkaz: balicek

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("balicek", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu balicek

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("balicek", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `for index in range(3):` – zopakuje odsazené řádky 3×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(3):
        pass
player.on_chat("balicek", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `blocks.fill(GLASS, world(355 + index * 4, -60, -6), world(357 + index * 4, -58, -4), FillOperation.HOLLOW)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(3):
        blocks.fill(GLASS, world(355 + index * 4, -60, -6), world(357 + index * 4, -58, -4), FillOperation.HOLLOW)
player.on_chat("balicek", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `blocks.place(GOLD_BLOCK, world(356 + index * 4, -59, -5))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(3):
        blocks.fill(GLASS, world(355 + index * 4, -60, -6), world(357 + index * 4, -58, -4), FillOperation.HOLLOW)
        blocks.place(GOLD_BLOCK, world(356 + index * 4, -59, -5))
player.on_chat("balicek", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for index in range(3):
        blocks.fill(GLASS, world(355 + index * 4, -60, -6), world(357 + index * 4, -58, -4), FillOperation.HOLLOW)
        blocks.place(GOLD_BLOCK, world(356 + index * 4, -59, -5))
player.on_chat("balicek", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **balicek**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí tři skleněné krabice a v každé je vidět zlatý blok. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Frank Leary) vyber „Zkontroluj můj úkol“.
