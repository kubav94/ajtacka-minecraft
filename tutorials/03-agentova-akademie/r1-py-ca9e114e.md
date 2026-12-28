### @diffs false
### @hideIteration true

# Úkol 2: Zatáčky

```template
#
```

```ghost
def on_chat():
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 5)
player.on_chat("zatoc", on_chat)
```

## Úkol 2: Zatáčky @showdialog

**Sofie:** Mega! Na zahradě je rybníček a před cílem stojí živý plot, takže rovně to nejde. Agent musí zatáčet.

Pošli ho: 6 kroků dopředu, otoč vlevo, 4 kroky, otoč vpravo, 5 kroků. Cíl je zelená dlaždice. Chatový příkaz: zatoc

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("zatoc", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu zatoc

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("zatoc", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `agent.move(FORWARD, 6)` – Agent jde vpřed, počet kroků: 6

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.move(FORWARD, 6)
player.on_chat("zatoc", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `agent.turn(LEFT_TURN)` – Agent se otočí vlevo
- `agent.move(FORWARD, 4)` – Agent jde vpřed, počet kroků: 4

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
player.on_chat("zatoc", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo
- `agent.move(FORWARD, 5)` – Agent jde vpřed, počet kroků: 5

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 5)
player.on_chat("zatoc", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 5)
player.on_chat("zatoc", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zatoc**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zelené dlaždici.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
