### @diffs false
### @hideIteration true

# Úkol 19: Sklep archivu

```template
#
```

```ghost
def on_chat():
    player.execute("effect @s night_vision 600 0 true")
    for index in range(4):
        blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))
player.on_chat("sklep", on_chat)
```

## Úkol 19: Sklep archivu @showdialog

**Caitlyn McKee:** Pozor na hlavu! Sklep archivu, vypínač nikde. Stará evidence musí být někde tady, ale takhle nic nenajdeme.

Nejdřív si programem zapni noční vidění. Pak polož podél regálu čtyři lucerny, mezi každými dvěma jsou dva volné bloky. Zůstanou svítit i pro ostatní.

Stiskni C a naprogramuj to. Chatový příkaz: sklep

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("sklep", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu sklep

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("sklep", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `player.execute("effect @s night_vision 600 0 true")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    player.execute("effect @s night_vision 600 0 true")
player.on_chat("sklep", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `for index in range(4):` – zopakuje odsazené řádky 4×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    player.execute("effect @s night_vision 600 0 true")
    for index in range(4):
        pass
player.on_chat("sklep", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    player.execute("effect @s night_vision 600 0 true")
    for index in range(4):
        blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))
player.on_chat("sklep", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    player.execute("effect @s night_vision 600 0 true")
    for index in range(4):
        blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))
player.on_chat("sklep", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sklep**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Vidíš na cestu a podél regálu svítí čtyři lucerny. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Caitlyn McKee) vyber „Zkontroluj můj úkol“.
