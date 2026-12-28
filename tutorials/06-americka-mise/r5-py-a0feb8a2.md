### @diffs false
### @hideIteration true

# Úkol 6: Fakta, ne příběhy

```template
#
```

```ghost
def on_chat():
    vypovedi = [1, 0, 1, 1, 0, 1, 1]
    fakta = 0
    dojmy = 0
    for index in range(7):
        if vypovedi[index] == 1:
            fakta += 1
        else:
            dojmy += 1
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.REPLACE)
    blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.REPLACE)
player.on_chat("fakta", on_chat)
```

## Úkol 6: Fakta, ne příběhy @showdialog

**Frank Leary:** Detektiv Frank Leary, newyorská policie. Potřebuju fakta, ne příběhy. Máme sedm výpovědí svědků. Jednička je fakt, nula je jen dojem.

Spočítej obojí najednou a postav mi graf: vlevo zelený sloupec faktů, vpravo oranžový sloupec dojmů. Pak uvidíme, jestli máme dost.

Stiskni C a naprogramuj to. Chatový příkaz: fakta

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("fakta", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu fakta

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("fakta", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `vypovedi = [1, 0, 1, 1, 0, 1, 1]` – seznam vypovedi; první položka má číslo 0
- `fakta = 0` – proměnná fakta dostane hodnotu 0
- `dojmy = 0` – proměnná dojmy dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vypovedi = [1, 0, 1, 1, 0, 1, 1]
    fakta = 0
    dojmy = 0
player.on_chat("fakta", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `for index in range(7):` – zopakuje odsazené řádky 7×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vypovedi = [1, 0, 1, 1, 0, 1, 1]
    fakta = 0
    dojmy = 0
    for index in range(7):
        pass
player.on_chat("fakta", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `if vypovedi[index] == 1:` – když podmínka platí, provede odsazené řádky, jinak ty za else
- `fakta += 1` – proměnná fakta se zvětší o 1
- `else:` – co se stane, když podmínka neplatí
- `dojmy += 1` – proměnná dojmy se zvětší o 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vypovedi = [1, 0, 1, 1, 0, 1, 1]
    fakta = 0
    dojmy = 0
    for index in range(7):
        if vypovedi[index] == 1:
            fakta += 1
        else:
            dojmy += 1
player.on_chat("fakta", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vypovedi = [1, 0, 1, 1, 0, 1, 1]
    fakta = 0
    dojmy = 0
    for index in range(7):
        if vypovedi[index] == 1:
            fakta += 1
        else:
            dojmy += 1
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.REPLACE)
player.on_chat("fakta", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    vypovedi = [1, 0, 1, 1, 0, 1, 1]
    fakta = 0
    dojmy = 0
    for index in range(7):
        if vypovedi[index] == 1:
            fakta += 1
        else:
            dojmy += 1
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.REPLACE)
    blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.REPLACE)
player.on_chat("fakta", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    vypovedi = [1, 0, 1, 1, 0, 1, 1]
    fakta = 0
    dojmy = 0
    for index in range(7):
        if vypovedi[index] == 1:
            fakta += 1
        else:
            dojmy += 1
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.REPLACE)
    blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.REPLACE)
player.on_chat("fakta", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **fakta**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí dva sloupce: zelený je vyšší než oranžový. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Frank Leary) vyber „Zkontroluj můj úkol“.
