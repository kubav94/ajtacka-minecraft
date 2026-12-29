### @diffs false
### @hideIteration true

# Úkol 9: Zelený klíč

```template
#
```

```ghost
def on_chat():
    klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    klic = ""
    pokus = 0
    while klic != "zeleny":
        klic = str(klice.pop())
        pokus += 1
    blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.REPLACE)
player.on_chat("klic", on_chat)
```

## Úkol 9: Zelený klíč @showdialog

**Valerian Drake:** Pod kobercem byl poklop a v něm díra plná klíčů! Skoro všechny jsou modré, ale my potřebujeme zelený. Je to jako oslík na výletě, který se pořád ptá: „Už tam budem?“ A ptá se, dokud tam nejsou.

Dokud klíč není zelený, vytáhni z díry další. Počítej pokusy a na konci postav tolik zelených bloků, kolik jich bylo.

Stiskni C a naprogramuj to. Chatový příkaz: klic

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("klic", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu klic

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("klic", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `klice = ["modry", "zeleny", "cerveny", "modry", "modry"]` – seznam klice; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
player.on_chat("klic", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `klic = ""` – proměnná klic dostane hodnotu ""
- `pokus = 0` – proměnná pokus dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    klic = ""
    pokus = 0
player.on_chat("klic", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `while klic != "zeleny":` – opakuje odsazené řádky, dokud podmínka platí

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    klic = ""
    pokus = 0
    while klic != "zeleny":
        pass
player.on_chat("klic", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `klic = str(klice.pop())` – vezme ze seznamu klice poslední položku a jako text (str) ji uloží do klic
- `pokus += 1` – proměnná pokus se zvětší o 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    klic = ""
    pokus = 0
    while klic != "zeleny":
        klic = str(klice.pop())
        pokus += 1
player.on_chat("klic", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    klic = ""
    pokus = 0
    while klic != "zeleny":
        klic = str(klice.pop())
        pokus += 1
    blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.REPLACE)
player.on_chat("klic", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    klic = ""
    pokus = 0
    while klic != "zeleny":
        klic = str(klice.pop())
        pokus += 1
    blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.REPLACE)
player.on_chat("klic", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **klic**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi leží čtyři zelené bloky. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
