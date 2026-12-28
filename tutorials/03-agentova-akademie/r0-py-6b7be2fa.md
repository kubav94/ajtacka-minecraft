### @diffs false
### @hideIteration true

# Úkol 1: První kroky

```template
#
```

```ghost
def on_chat():
    agent.move(FORWARD, 8)
player.on_chat("jed", on_chat)
```

## Úkol 1: První kroky @showdialog

**Ben:** Vítej na Agentově výcviku! Postavil jsem ho na zahradě vily Víla: dvacet stanovišť, pět zón. Než Agenta pošleme po stopách, musí se naučit chodit.

Agent stojí na světle modré dlaždici, otočený na východ. Pošli ho na zelenou: 8 kroků dopředu. Chatový příkaz: jed

## Krok 1 z 2

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("jed", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu jed

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("jed", on_chat)
```

## Krok 2 z 2

Doplň do programu:

- `agent.move(FORWARD, 8)` – Agent jde vpřed, počet kroků: 8

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.move(FORWARD, 8)
player.on_chat("jed", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    agent.move(FORWARD, 8)
player.on_chat("jed", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **jed**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí přesně na zelené dlaždici.

Agent se spletl? U postavy (Ben) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
