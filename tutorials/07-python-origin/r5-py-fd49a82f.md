### @diffs false
### @hideIteration true

# Úkol 6: Funkce na schody

```template
#
```

```ghost
def krok():
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)

def on_chat():
    for index in range(4):
        krok()
player.on_chat("krok", on_chat)
```

## Úkol 6: Funkce na schody @showdialog

**Valerian Drake:** Chodba plná zatáček! Všimni si, že se pořád opakuje to samé: dva kroky vpřed, vlevo, krok a zase vpravo.

Psát to čtyřikrát by byla otrava. Napiš funkci krok, která to umí jednou. Pak ji čtyřikrát zavolej. Agent dojde na zlatou dlaždici.

Stiskni C a naprogramuj to. Chatový příkaz: krok

## Krok 1 z 4

Začni psát program:

- `def krok():` – vlastní funkce krok
- `agent.move(FORWARD, 2)` – Agent jde vpřed, počet kroků: 2

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def krok():
    agent.move(FORWARD, 2)
```

## Krok 2 z 4

Doplň do programu:

- `agent.turn(LEFT_TURN)` – Agent se otočí vlevo
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1
- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo

Celý program po tomhle kroku: žárovka 💡

```python
def krok():
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)
```

## Krok 3 z 4

Doplň do programu:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `krok()` – zavolá funkci krok
- `player.on_chat("krok", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu krok

Celý program po tomhle kroku: žárovka 💡

```python
def krok():
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)

def on_chat():
    krok()
player.on_chat("krok", on_chat)
```

## Krok 4 z 4

Uprav program, změnily se tyhle řádky:

- `for index in range(4):` – zopakuje odsazené řádky 4×
- `krok()` – zavolá funkci krok

Celý program po tomhle kroku: žárovka 💡

```python
def krok():
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)

def on_chat():
    for index in range(4):
        krok()
player.on_chat("krok", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def krok():
    agent.move(FORWARD, 2)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(RIGHT_TURN)

def on_chat():
    for index in range(4):
        krok()
player.on_chat("krok", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **krok**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlaté dlaždici.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
