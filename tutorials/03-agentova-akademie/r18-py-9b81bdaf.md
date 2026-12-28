### @diffs false
### @hideIteration true

# Úkol 19: Dvě ohrady

```template
#
```

```ghost
def ohrada(strana):
    for i in range(4):
        for j in range(strana):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.turn(RIGHT_TURN)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    ohrada(3)
    agent.move(FORWARD, 6)
    ohrada(5)
player.on_chat("ohrady", on_chat)
```

## Úkol 19: Dvě ohrady @showdialog

**Sofie:** Dvě ohrady pro stroje: malá o straně 3 a velká o straně 5. Stejný postup, jen jiná velikost. Funkce ohrada(strana) ti ji postaví jakkoli velkou.

Funkce ohrada(strana): 4× (strana× vpřed o 1 a umísti dolů, pak otoč vpravo). Postav malou, přesuň se vpřed o 6 a postav velkou (5). Chatový příkaz: ohrady

## Krok 1 z 3

Začni psát program:

- `def ohrada(strana):` – vlastní funkce ohrada, dostane: strana

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def ohrada(strana):
    pass
```

## Krok 2 z 3

Doplň do programu:

- `for i in range(4):` – zopakuje odsazené řádky 4×
- `for j in range(strana):` – zopakuje odsazené řádky strana×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1
- `agent.place(DOWN)` – Agent položí blok dolů
- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo

Celý program po tomhle kroku: žárovka 💡

```python
def ohrada(strana):
    for i in range(4):
        for j in range(strana):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.turn(RIGHT_TURN)
```

## Krok 3 z 3

Doplň do programu:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `agent.set_item(PLANKS_OAK, 64, 1)` – Agent dostane do kapsy 1 bloky PLANKS_OAK, kusů: 64
- `ohrada(3)` – zavolá funkci ohrada
- `agent.move(FORWARD, 6)` – Agent jde vpřed, počet kroků: 6
- `ohrada(5)` – zavolá funkci ohrada
- `player.on_chat("ohrady", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu ohrady

Celý program po tomhle kroku: žárovka 💡

```python
def ohrada(strana):
    for i in range(4):
        for j in range(strana):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.turn(RIGHT_TURN)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    ohrada(3)
    agent.move(FORWARD, 6)
    ohrada(5)
player.on_chat("ohrady", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def ohrada(strana):
    for i in range(4):
        for j in range(strana):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.turn(RIGHT_TURN)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    ohrada(3)
    agent.move(FORWARD, 6)
    ohrada(5)
player.on_chat("ohrady", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ohrady**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Malá i velká ohrada jsou hotové. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
