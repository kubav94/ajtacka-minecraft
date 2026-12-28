### @diffs false
### @hideIteration true

# Úkol 18: Funkce s číslem

```template
#
```

```ghost
def sloup(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)
    agent.move(FORWARD, 3)
    agent.move(DOWN, vyska)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    sloup(1)
    sloup(3)
    sloup(2)
player.on_chat("sloupy", on_chat)
```

## Úkol 18: Funkce s číslem @showdialog

**Ben:** Sloupy mají být různě vysoké: jeden o 1, další o 3 a poslední o 2. Funkce sloup se tedy musí umět zeptat, jak vysoký má být. Té otázce se říká parametr.

Funkce sloup(vyska): opakuj vyska× umísti dolů a nahoru o 1, pak vpřed o 3 a dolů o vyska. Zavolej: sloup 1, sloup 3, sloup 2. Chatový příkaz: sloupy

## Krok 1 z 4

Začni psát program:

- `def sloup(vyska):` – vlastní funkce sloup, dostane: vyska

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def sloup(vyska):
    pass
```

## Krok 2 z 4

Doplň do programu:

- `for i in range(vyska):` – zopakuje odsazené řádky vyska×
- `agent.place(DOWN)` – Agent položí blok dolů
- `agent.move(UP, 1)` – Agent jde nahoru, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)
```

## Krok 3 z 4

Doplň do programu:

- `agent.move(FORWARD, 3)` – Agent jde vpřed, počet kroků: 3
- `agent.move(DOWN, vyska)` – Agent jde dolů, počet kroků: vyska

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)
    agent.move(FORWARD, 3)
    agent.move(DOWN, vyska)
```

## Krok 4 z 4

Doplň do programu:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `agent.set_item(PLANKS_OAK, 64, 1)` – Agent dostane do kapsy 1 bloky PLANKS_OAK, kusů: 64
- `agent.move(FORWARD, 3)` – Agent jde vpřed, počet kroků: 3
- `sloup(1)` – zavolá funkci sloup
- `sloup(3)` – zavolá funkci sloup
- `sloup(2)` – zavolá funkci sloup
- a další řádky (celkem 7), najdeš je v nápovědě

Celý program po tomhle kroku: žárovka 💡

```python
def sloup(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)
    agent.move(FORWARD, 3)
    agent.move(DOWN, vyska)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    sloup(1)
    sloup(3)
    sloup(2)
player.on_chat("sloupy", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def sloup(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)
    agent.move(FORWARD, 3)
    agent.move(DOWN, vyska)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    agent.move(FORWARD, 3)
    sloup(1)
    sloup(3)
    sloup(2)
player.on_chat("sloupy", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sloupy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Sloupy mají výšku 1, 3 a 2. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Ben) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
