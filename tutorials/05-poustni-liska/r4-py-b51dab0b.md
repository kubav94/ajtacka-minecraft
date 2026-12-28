### @diffs false
### @hideIteration true

# Úkol 5: Tma v pyramidě

```template
#
```

```ghost
def on_chat():
    for i in range(4):
        for j in range(3):
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))
player.on_chat("svetla", on_chat)
```

## Úkol 5: Tma v pyramidě @showdialog

**Sofie:** Jsme uvnitř a není vidět ani na krok! V podlaze je ale dvanáct černých kamenů: čtyři řady po třech. Vyměň je za Zářivý kámen a celý sál se rozsvítí.

Dvanáctkrát „umísti“ psát nebudeme. Vlož cyklus do cyklu: vnější projde řady, vnitřní tři kameny v řadě. Pan Nobody má prý rád tmu. My ne.

Stiskni C a naprogramuj to. Chatový příkaz: svetla

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("svetla", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu svetla

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("svetla", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `for i in range(4):` – zopakuje odsazené řádky 4×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(4):
        pass
player.on_chat("svetla", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `for j in range(3):` – zopakuje odsazené řádky 3×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(4):
        for j in range(3):
            pass
player.on_chat("svetla", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `blocks.place(GLOWSTONE, world(67, -61, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(4):
        for j in range(3):
            blocks.place(GLOWSTONE, world(67, -61, -4))
player.on_chat("svetla", on_chat)
```

## Krok 5 z 6

Uprav program, změnily se tyhle řádky:

- `blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(4):
        for j in range(3):
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4))
player.on_chat("svetla", on_chat)
```

## Krok 6 z 6

Uprav program, změnily se tyhle řádky:

- `blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(4):
        for j in range(3):
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))
player.on_chat("svetla", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for i in range(4):
        for j in range(3):
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))
player.on_chat("svetla", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **svetla**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V podlaze svítí dvanáct zářivých kamenů a je vidět celý sál. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
