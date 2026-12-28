### @diffs false
### @hideIteration true

# Lekce 3: Krabička s medvídky

```template
#
```

```ghost
def on_chat():
    x = 40
    y = -60
    z = -3
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
    z = z + 4
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
player.on_chat("stopa", on_chat)
```

## Lekce 3: Krabička s medvídky @showdialog

**Ben:** Proměnná je jako krabička. Napíšeš na ni jméno a dáš do ní číslo, třeba počet gumových medvídků. Když se číslo změní, krabička zůstane stejná.

Schoval jsem dvě stopy. Ulož si do proměnných x = 40, y = -60, z = -3 a polož na to místo Ruditový blok. Druhá stopa je o 4 bloky dál na jih: zvětši z o 4 a polož druhý blok. Chatový příkaz: stopa

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("stopa", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu stopa

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("stopa", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `x = 40` – proměnná x dostane hodnotu 40
- `y = -60` – výsledek se uloží do proměnné y
- `z = -3` – výsledek se uloží do proměnné z

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    x = 40
    y = -60
    z = -3
player.on_chat("stopa", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `blocks.place(REDSTONE_BLOCK, world(x, y, z))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    x = 40
    y = -60
    z = -3
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
player.on_chat("stopa", on_chat)
```

## Krok 4 z 5

Doplň do programu:

- `z = z + 4` – výsledek se uloží do proměnné z

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    x = 40
    y = -60
    z = -3
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
    z = z + 4
player.on_chat("stopa", on_chat)
```

## Krok 5 z 5

Doplň do programu:

- `blocks.place(REDSTONE_BLOCK, world(x, y, z))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    x = 40
    y = -60
    z = -3
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
    z = z + 4
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
player.on_chat("stopa", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    x = 40
    y = -60
    z = -3
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
    z = z + 4
    blocks.place(REDSTONE_BLOCK, world(x, y, z))
player.on_chat("stopa", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **stopa**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na obou bílých dlaždicích stojí Ruditový blok. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Ben) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
