### @diffs false
### @hideIteration true

# Úkol 2: Žluté taxi

```template
#
```

```ghost
def jed():
    while not agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.move(FORWARD, 1)

def on_chat():
    jed()
    agent.turn(RIGHT_TURN)
    jed()
    agent.turn(RIGHT_TURN)
    jed()
player.on_chat("taxi", on_chat)
```

## Úkol 2: Žluté taxi @showdialog

**Sofie:** Taxi do hotelu bude řídit Agent. Ulice v New Yorku jsou rovné jako podle pravítka, jen nikdo neví, jak jsou dlouhé. Na konci každé ulice leží balík sena.

Napiš funkci jed: dokud před tebou nic není, jeď vpřed. Pak ji třikrát zavolej a mezi jízdami zatoč vpravo. Taxi má zastavit na zlaté dlaždici.

Stiskni C a naprogramuj to. Chatový příkaz: taxi

## Krok 1 z 6

Začni psát program:

- `def jed():` – vlastní funkce jed

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def jed():
    pass
```

## Krok 2 z 6

Doplň do programu:

- `while not agent.detect(AgentDetection.BLOCK, FORWARD):` – opakuje odsazené řádky, dokud podmínka platí

Celý program po tomhle kroku: žárovka 💡

```python
def jed():
    while not agent.detect(AgentDetection.BLOCK, FORWARD):
        pass
```

## Krok 3 z 6

Doplň do programu:

- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def jed():
    while not agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.move(FORWARD, 1)
```

## Krok 4 z 6

Doplň do programu:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `jed()` – zavolá funkci jed
- `player.on_chat("taxi", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu taxi

Celý program po tomhle kroku: žárovka 💡

```python
def jed():
    while not agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.move(FORWARD, 1)

def on_chat():
    jed()
player.on_chat("taxi", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo
- `jed()` – zavolá funkci jed

Celý program po tomhle kroku: žárovka 💡

```python
def jed():
    while not agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.move(FORWARD, 1)

def on_chat():
    jed()
    agent.turn(RIGHT_TURN)
    jed()
player.on_chat("taxi", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo
- `jed()` – zavolá funkci jed

Celý program po tomhle kroku: žárovka 💡

```python
def jed():
    while not agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.move(FORWARD, 1)

def on_chat():
    jed()
    agent.turn(RIGHT_TURN)
    jed()
    agent.turn(RIGHT_TURN)
    jed()
player.on_chat("taxi", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def jed():
    while not agent.detect(AgentDetection.BLOCK, FORWARD):
        agent.move(FORWARD, 1)

def on_chat():
    jed()
    agent.turn(RIGHT_TURN)
    jed()
    agent.turn(RIGHT_TURN)
    jed()
player.on_chat("taxi", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **taxi**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlaté dlaždici u hotelu.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
