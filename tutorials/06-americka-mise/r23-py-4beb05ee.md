### @diffs false
### @hideIteration true

# Úkol 24: Piknik v Harvard Yardu

```template
#
```

```ghost
def on_chat():
    for radek in range(4):
        for sloupec in range(8):
            if (radek + sloupec) % 2 == 0:
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            else:
                blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))
player.on_chat("piknik", on_chat)
```

## Úkol 24: Piknik v Harvard Yardu @showdialog

**Sofie:** PIKNIK! A tentokrát doopravdy, žádný kód. Všichni jsou v pořádku a slunce svítí. Chybí jen velká kostkovaná deka.

Deka má 4 řady a 8 sloupců. Červená a bílá se střídají v řadách i ve sloupcích jako na šachovnici. Trik: sečti číslo řady a sloupce. Když je součet sudý, je políčko červené.

Stiskni C a naprogramuj to. Chatový příkaz: piknik

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("piknik", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu piknik

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("piknik", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `for radek in range(4):` – zopakuje odsazené řádky 4×
- `for sloupec in range(8):` – zopakuje odsazené řádky 8×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for radek in range(4):
        for sloupec in range(8):
            pass
player.on_chat("piknik", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `if (radek + sloupec) % 2 == 0:` – když podmínka platí, provede odsazené řádky
- `blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for radek in range(4):
        for sloupec in range(8):
            if (radek + sloupec) % 2 == 0:
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
player.on_chat("piknik", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `else:` – co se stane, když podmínka neplatí
- `blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for radek in range(4):
        for sloupec in range(8):
            if (radek + sloupec) % 2 == 0:
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            else:
                blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))
player.on_chat("piknik", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for radek in range(4):
        for sloupec in range(8):
            if (radek + sloupec) % 2 == 0:
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            else:
                blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))
player.on_chat("piknik", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **piknik**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na trávě leží červenobílá kostkovaná deka. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
