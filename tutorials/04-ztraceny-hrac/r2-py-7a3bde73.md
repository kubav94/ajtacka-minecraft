### @diffs false
### @hideIteration true

# Úkol 3: Zpráva z micro:bitu

```template
#
```

```ghost
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
        znak = String.from_char_code(kod)
        if znak == "V":
            agent.move(FORWARD, 1)
        elif znak == "L":
            agent.turn(LEFT_TURN)
        elif znak == "P":
            agent.turn(RIGHT_TURN)
        elif znak == "Z":
            agent.place(DOWN)
player.on_chat("sifra", on_chat)
```

## Úkol 3: Zpráva z micro:bitu @showdialog

**Sofie:** V hamakách jsme si s Benem posílali zprávy přes micro:bity. Šifrou: každé písmeno posuneme v abecedě o 2. A je C, B je D. Na konci se abeceda vrací: Y je A, Z je B.

Zachytila jsem Benovu zprávu: XXBXXNXXBRXXXBRXXXXBNXXXBXX. Je to trasa pro Agenta. V znamená krok vpřed, L otoč vlevo, P otoč vpravo, Z zapal lampu do díry pod sebou. Napiš program, který zprávu rozšifruje a Agent podle ní půjde. Chatový příkaz: sifra

## Krok 1 z 11

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("sifra", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu sifra

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("sifra", on_chat)
```

## Krok 2 z 11

Doplň do programu:

- `zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"` – proměnná zprava dostane hodnotu "XXBXXNXXBRXXXBRXXXXBNXXXBXX"

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
player.on_chat("sifra", on_chat)
```

## Krok 3 z 11

Doplň do programu:

- `agent.set_item(GLOWSTONE, 64, 1)` – Agent dostane do kapsy 1 bloky GLOWSTONE, kusů: 64

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
player.on_chat("sifra", on_chat)
```

## Krok 4 z 11

Doplň do programu:

- `for index in range(len(zprava)):` – zopakuje odsazené řádky len(zprava)×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        pass
player.on_chat("sifra", on_chat)
```

## Krok 5 z 11

Doplň do programu:

- `kod = zprava.char_code_at(index) - 2` – výsledek se uloží do proměnné kod

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
player.on_chat("sifra", on_chat)
```

## Krok 6 z 11

Doplň do programu:

- `if kod < 65:` – když podmínka platí, provede odsazené řádky
- `kod = kod + 26` – výsledek se uloží do proměnné kod

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
player.on_chat("sifra", on_chat)
```

## Krok 7 z 11

Doplň do programu:

- `znak = String.from_char_code(kod)` – výsledek se uloží do proměnné znak

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
        znak = String.from_char_code(kod)
player.on_chat("sifra", on_chat)
```

## Krok 8 z 11

Doplň do programu:

- `if znak == "V":` – když podmínka platí, provede odsazené řádky
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
        znak = String.from_char_code(kod)
        if znak == "V":
            agent.move(FORWARD, 1)
player.on_chat("sifra", on_chat)
```

## Krok 9 z 11

Doplň do programu:

- `elif znak == "L":` – další možnost, když předchozí podmínka neplatila
- `agent.turn(LEFT_TURN)` – Agent se otočí vlevo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
        znak = String.from_char_code(kod)
        if znak == "V":
            agent.move(FORWARD, 1)
        elif znak == "L":
            agent.turn(LEFT_TURN)
player.on_chat("sifra", on_chat)
```

## Krok 10 z 11

Doplň do programu:

- `elif znak == "P":` – další možnost, když předchozí podmínka neplatila
- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
        znak = String.from_char_code(kod)
        if znak == "V":
            agent.move(FORWARD, 1)
        elif znak == "L":
            agent.turn(LEFT_TURN)
        elif znak == "P":
            agent.turn(RIGHT_TURN)
player.on_chat("sifra", on_chat)
```

## Krok 11 z 11

Doplň do programu:

- `elif znak == "Z":` – další možnost, když předchozí podmínka neplatila
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
        znak = String.from_char_code(kod)
        if znak == "V":
            agent.move(FORWARD, 1)
        elif znak == "L":
            agent.turn(LEFT_TURN)
        elif znak == "P":
            agent.turn(RIGHT_TURN)
        elif znak == "Z":
            agent.place(DOWN)
player.on_chat("sifra", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.set_item(GLOWSTONE, 64, 1)
    for index in range(len(zprava)):
        kod = zprava.char_code_at(index) - 2
        if kod < 65:
            kod = kod + 26
        znak = String.from_char_code(kod)
        if znak == "V":
            agent.move(FORWARD, 1)
        elif znak == "L":
            agent.turn(LEFT_TURN)
        elif znak == "P":
            agent.turn(RIGHT_TURN)
        elif znak == "Z":
            agent.place(DOWN)
player.on_chat("sifra", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sifra**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Všechny díry na cestě svítí a Agent stojí na zelené dlaždici. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
