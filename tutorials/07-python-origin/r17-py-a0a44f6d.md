### @diffs false
### @hideIteration true

# Úkol 18: Jméno detektiva

```template
#
```

```ghost
def on_chat():
    jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(275, -60, -5), EAST)
    player.execute("summon fireworks_rocket 280 -52 -3")
    player.execute("give @s compass")
player.on_chat("jmeno", on_chat)
```

## Úkol 18: Jméno detektiva @showdialog

**Valerian Drake:** Poslední dveře se ptají: Jak se jmenuje detektiv, který případ vyřešil? Mohl bych napsat VD, Valerian Drake. Ale tenhle případ jsi vyřešil ty.

Ulož do proměnné jmeno svoje dvě iniciály a vytiskni je ze zlata. K tomu ohňostroj a kompas na památku, ať vždycky najdeš cestu.

Stiskni C a naprogramuj to. Chatový příkaz: jmeno

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("jmeno", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu jmeno

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("jmeno", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `jmeno = "VD"` – proměnná jmeno dostane hodnotu "VD"

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    jmeno = "VD"
player.on_chat("jmeno", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `blocks.print(jmeno, GOLD_BLOCK, world(275, -60, -5), EAST)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(275, -60, -5), EAST)
player.on_chat("jmeno", on_chat)
```

## Krok 4 z 5

Doplň do programu:

- `player.execute("summon fireworks_rocket 280 -52 -3")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(275, -60, -5), EAST)
    player.execute("summon fireworks_rocket 280 -52 -3")
player.on_chat("jmeno", on_chat)
```

## Krok 5 z 5

Doplň do programu:

- `player.execute("give @s compass")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(275, -60, -5), EAST)
    player.execute("summon fireworks_rocket 280 -52 -3")
    player.execute("give @s compass")
player.on_chat("jmeno", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    jmeno = "VD"
    blocks.print(jmeno, GOLD_BLOCK, world(275, -60, -5), EAST)
    player.execute("summon fireworks_rocket 280 -52 -3")
    player.execute("give @s compass")
player.on_chat("jmeno", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **jmeno**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zdi svítí tvoje iniciály, vybuchl ohňostroj a máš kompas. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
