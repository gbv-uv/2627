# Úkoly pro začínající programátory v Pythonu

## 1. Přepočet času

Napište funkci `format_cas(sekundy)`, která převede počet sekund (`int`) na text `"H:MM:SS"`. Využijte `//` a `%`.

```python
format_cas(3725)  # "1:02:05"
format_cas(59)    # "0:00:59"
```

---

## 2. Součet číslic a kontrola dělitelnosti

1. Napište funkci `soucet_cislic(n)` pro kladné celé číslo **bez použití `str()`**. Využijte `% 10` a `// 10`.
2. Napište funkci `je_delitelne_souctem(n)`, která vrátí `True`, pokud je `n` dělitelné součtem svých číslic.

```python
soucet_cislic(1234)          # 10
je_delitelne_souctem(18)     # True  (18 % 9 == 0)
je_delitelne_souctem(19)     # False
```

---

## 3. Statistika seznamu

Napište funkci `statistika(cisla)`, která z listu `float` vrátí list `[minimum, maximum, průměr]`.

- Bez `min()`, `max()` a `sum()`, pouze cyklem.
- Průměr zaokrouhlete na 2 desetinná místa.

```python
statistika([2.5, 4.0, 1.5, 3.0])  # [1.5, 4.0, 2.75]
```

---

## 4. Filtrace sudých a lichých

1. Napište funkci `rozdel(cisla)`, která z listu `int` vrátí dva listy: sudá a lichá čísla (zachovejte pořadí).
2. Napište funkci `soucet_sudych_na_lichych_pozicich(cisla)`, která sečte sudá čísla stojící na lichých indexech.

```python
rozdel([1, 2, 3, 4, 5, 6])
# ([2, 4, 6], [1, 3, 5])

soucet_sudych_na_lichych_pozicich([1, 2, 3, 4, 5, 7])
# 6
```

---

## 5. Studenti (list slovníků)

Dáno:

```python
studenti = [
    {"jmeno": "Anna", "body": 87.5},
    {"jmeno": "Petr", "body": 45.0},
    {"jmeno": "Eva",  "body": 62.5},
    {"jmeno": "Jan",  "body": 91.0},
]
```

Napište funkce:

- `prumer_bodu(studenti)` → průměr bodů (`float`)
- `uspesni(studenti, limit)` → list jmen studentů s `body >= limit`
- `nejlepsi(studenti)` → slovník studenta s nejvíce body

```python
uspesni(studenti, 60)  # ["Anna", "Eva", "Jan"]
```

---

## 6. Mini skladový systém

Dáno:

```python
sklad = [
    {"nazev": "šroub",    "cena": 2.5, "pocet": 100},
    {"nazev": "matice",   "cena": 1.2, "pocet": 0},
    {"nazev": "podložka", "cena": 0.8, "pocet": 250},
]
```

Napište funkce:

- `hodnota_skladu(sklad)` → celková hodnota (`cena * pocet`)
- `vyprodano(sklad)` → list názvů položek s `pocet == 0`
- `prodej(sklad, nazev, mnozstvi)` → sníží počet; pokud je skladem méně, nic nezmění a vrátí `False`, jinak `True`
- `vypis(sklad)` → vytiskne řádky ve formátu `šroub: 100 ks × 2.5 Kč`

```python
hodnota_skladu(sklad)        # 450.0
vyprodano(sklad)             # ["matice"]
prodej(sklad, "šroub", 30)   # True
prodej(sklad, "šroub", 500)  # False
```
