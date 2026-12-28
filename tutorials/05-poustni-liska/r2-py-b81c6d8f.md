### @diffs false
### @hideIteration true

# Úkol 3: Stín v uličkách

```template
#
```

```ghost
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        if agent.detect(AgentDetection.BLOCK, FORWARD):
            agent.turn(RIGHT_TURN)
        else:
            agent.move(FORWARD, 1)
player.on_chat("ulicka", on_chat)
```

## Úkol 3: Stín v uličkách @showdialog

**Valerian Drake:** Valerian Drake. Ten muž v černé košili nás sleduje od rána. Setřeseme ho v uličkách a Agent půjde první.

Nevím, jak jsou uličky dlouhé, a tak kroky nepočítej. Pravidlo je jednoduché: stojí před tebou sudy? Otoč se vpravo. Jinak jdi o krok dál. A tohle opakuj, dokud pod Agentem není zlatá dlaždice.

Stiskni C a naprogramuj to. Chatový příkaz: ulicka

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("ulicka", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu ulicka

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("ulicka", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:` – opakuje odsazené řádky, dokud podmínka platí

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        pass
player.on_chat("ulicka", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `if agent.detect(AgentDetection.BLOCK, FORWARD):` – když podmínka platí, provede odsazené řádky
- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        if agent.detect(AgentDetection.BLOCK, FORWARD):
            agent.turn(RIGHT_TURN)
player.on_chat("ulicka", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `else:` – co se stane, když podmínka neplatí
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        if agent.detect(AgentDetection.BLOCK, FORWARD):
            agent.turn(RIGHT_TURN)
        else:
            agent.move(FORWARD, 1)
player.on_chat("ulicka", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        if agent.detect(AgentDetection.BLOCK, FORWARD):
            agent.turn(RIGHT_TURN)
        else:
            agent.move(FORWARD, 1)
player.on_chat("ulicka", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ulicka**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlaté dlaždici uprostřed tržiště.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
