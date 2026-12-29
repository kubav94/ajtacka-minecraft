### @diffs false
### @hideIteration true

# Úkol 2: Schůzka u muzea

```template
#
```

```ghost
def on_chat():
    kroky = [4, 3, 5, 2]
    for index in range(len(kroky)):
        agent.move(FORWARD, kroky[index])
        if index % 2 == 0:
            agent.turn(RIGHT_TURN)
        else:
            agent.turn(LEFT_TURN)
player.on_chat("cesta", on_chat)
```

## Úkol 2: Schůzka u muzea @showdialog

**Valerian Drake:** O půl desáté se mám sejít s Caitlyn u Egyptského muzea. Poslala mi cestu jako seznam čísel: 4, 3, 5, 2. Každé číslo říká, kolik kroků mám jít rovně. Po každém úseku se zatáčí, jednou vpravo, jednou vlevo a pořád dokola.

Vyzkoušej to nejdřív s Agentem. Má skončit na zlaté dlaždici.

Stiskni C a naprogramuj to. Chatový příkaz: cesta

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("cesta", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu cesta

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("cesta", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `kroky = [4, 3, 5, 2]` – seznam kroky; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    kroky = [4, 3, 5, 2]
player.on_chat("cesta", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `for index in range(len(kroky)):` – zopakuje odsazené řádky len(kroky)×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    kroky = [4, 3, 5, 2]
    for index in range(len(kroky)):
        pass
player.on_chat("cesta", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `agent.move(FORWARD, kroky[index])` – Agent jde vpřed, počet kroků: kroky[index]

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    kroky = [4, 3, 5, 2]
    for index in range(len(kroky)):
        agent.move(FORWARD, kroky[index])
player.on_chat("cesta", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `if index % 2 == 0:` – když podmínka platí, provede odsazené řádky
- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    kroky = [4, 3, 5, 2]
    for index in range(len(kroky)):
        agent.move(FORWARD, kroky[index])
        if index % 2 == 0:
            agent.turn(RIGHT_TURN)
player.on_chat("cesta", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `else:` – co se stane, když podmínka neplatí
- `agent.turn(LEFT_TURN)` – Agent se otočí vlevo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    kroky = [4, 3, 5, 2]
    for index in range(len(kroky)):
        agent.move(FORWARD, kroky[index])
        if index % 2 == 0:
            agent.turn(RIGHT_TURN)
        else:
            agent.turn(LEFT_TURN)
player.on_chat("cesta", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    kroky = [4, 3, 5, 2]
    for index in range(len(kroky)):
        agent.move(FORWARD, kroky[index])
        if index % 2 == 0:
            agent.turn(RIGHT_TURN)
        else:
            agent.turn(LEFT_TURN)
player.on_chat("cesta", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **cesta**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlaté dlaždici.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
