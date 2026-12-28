### @diffs false
### @hideIteration true

# Úkol 7: Ohrada

```template
#
```

```ghost
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(4):
        for j in range(4):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.turn(RIGHT_TURN)
player.on_chat("ohrada", on_chat)
```

## Úkol 7: Ohrada @showdialog

**Sofie:** Před garážemi se bude parkovat, a proto potřebujeme ohradu: čtverec 4 × 4 z prken. Strana ohrady jsou 4 kroky se značkou, rohů jsou 4. To je cyklus v cyklu.

Agent stojí v rohu ohrady. Pro každou ze 4 stran: 4× vpřed a položit prkno, pak otoč vpravo. Chatový příkaz: ohrada

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `agent.set_item(PLANKS_OAK, 64, 1)` – Agent dostane do kapsy 1 bloky PLANKS_OAK, kusů: 64
- `player.on_chat("ohrada", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu ohrada

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
player.on_chat("ohrada", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `for i in range(4):` – zopakuje odsazené řádky 4×
- `for j in range(4):` – zopakuje odsazené řádky 4×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(4):
        for j in range(4):
            pass
player.on_chat("ohrada", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(4):
        for j in range(4):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
player.on_chat("ohrada", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(4):
        for j in range(4):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.turn(RIGHT_TURN)
player.on_chat("ohrada", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(4):
        for j in range(4):
            agent.move(FORWARD, 1)
            agent.place(DOWN)
        agent.turn(RIGHT_TURN)
player.on_chat("ohrada", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ohrada**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Prkna tvoří čtverec 5 × 5 dlaždic. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
