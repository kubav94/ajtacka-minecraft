### @diffs false
### @hideIteration true

# Úkol 1: Model pyramidy

```template
#
```

```ghost
def on_chat():
    for index in range(5):
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.REPLACE)
    blocks.place(GOLD_BLOCK, world(9, -55, 0))
player.on_chat("pyramida", on_chat)
```

## Úkol 1: Model pyramidy @showdialog

**Sofie:** Vítej v Káhiře! Bydlíme v hotelu na ostrově Zamalek a máme případ. Jmenuje se Operace Pouštní liška.

Zítra jedeme do Gízy. Postav na písek model pyramidy, ať si naplánujeme cestu. Má pět pater. Každé patro je o 1 výš a ze všech stran o 1 užší. Navrch dej zlatou špičku.

Stiskni C a naprogramuj to. Chatový příkaz: pyramida

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("pyramida", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu pyramida

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("pyramida", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `for index in range(5):` – zopakuje odsazené řádky 5×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(5):
        pass
player.on_chat("pyramida", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `blocks.fill(SANDSTONE, world(5, -60, -4), world(13, -60, 4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(5):
        blocks.fill(SANDSTONE, world(5, -60, -4), world(13, -60, 4), FillOperation.REPLACE)
player.on_chat("pyramida", on_chat)
```

## Krok 4 z 6

Uprav program, změnily se tyhle řádky:

- `blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13, -60, 4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(5):
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13, -60, 4), FillOperation.REPLACE)
player.on_chat("pyramida", on_chat)
```

## Krok 5 z 6

Uprav program, změnily se tyhle řádky:

- `blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(5):
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.REPLACE)
player.on_chat("pyramida", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.place(GOLD_BLOCK, world(9, -55, 0))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(5):
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.REPLACE)
    blocks.place(GOLD_BLOCK, world(9, -55, 0))
player.on_chat("pyramida", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for index in range(5):
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.REPLACE)
    blocks.place(GOLD_BLOCK, world(9, -55, 0))
player.on_chat("pyramida", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pyramida**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na písku stojí pyramida z pěti pater a na špičce svítí zlatý blok. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
