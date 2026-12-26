# Python'da funksiyalar

## 1. Funksiya nima va nima uchun kerak?

Funksiya bu nom berilgan kod bo'lagi. Uni bir marta yozasiz, keyin nomini aytib xohlagancha ishlatasiz.

Hayotiy misol: choy damlash. Har safar "suv qaynat, choy sol, damla" deb aytmasdan, shunchaki "choy damla" deysiz.

Foydasi:
- bir xil kod qayta yozilmaydi;
- dastur qisqa va tushunarli bo'ladi;
- xato bitta joyda tuzatiladi.

`print()`, `input()`, `len()` ham funksiyalar, ular Python'da tayyor turadi.

## 2. def: funksiya yaratish

```python
def salom():
    print("Salom!")
```

- `def` funksiya yaratishni bildiradi
- `salom` funksiya nomi
- `()` ichiga ma'lumot yoziladi
- `:` qo'yish shart
- ichki kod 4 ta bo'sh joy bilan suriladi

Nom qoidalari: bo'sh joy bo'lmaydi, raqam bilan boshlanmaydi. To'g'ri: `salom_ber`. Xato: `salom ber`, `1salom`.

## 3. Funksiyani chaqirish

Funksiya yaratilgani bilan ishlamaydi, uni chaqirish kerak:

```python
def salom():
    print("Salom!")

salom()
salom()
```

Natija:
```
Salom!
Salom!
```

Yana bir misol:

```python
def chiziq():
    print("----------")

chiziq()
print("Menyu")
chiziq()
```

## 4. Parameters va Arguments

```python
def salom(ism):
    print("Salom,", ism)

salom("Ali")
salom("Vali")
```

`ism` parametr (bo'sh quti), `"Ali"` argument (qutiga solingan narsa).

Ikkita parametr:

```python
def qoshish(a, b):
    print(a + b)

qoshish(2, 3)     # 5
qoshish(10, 20)   # 30
```

Standart qiymat:

```python
def salom(ism="mehmon"):
    print("Salom,", ism)

salom()         # Salom, mehmon
salom("Sardor") # Salom, Sardor
```

Foydalanuvchidan olish:

```python
def salom(ism):
    print("Xush kelibsiz,", ism)

ismingiz = input("Ismingiz: ")
salom(ismingiz)
```

## 5. return: natijani qaytarish

`return` natijani qaytaradi, uni o'zgaruvchiga saqlash mumkin.

```python
def kvadrat(son):
    return son * son

natija = kvadrat(5)
print(natija)       # 25
print(natija + 1)   # 26
```

Farqi: `print` ekranga ko'rsatadi, `return` natijani dasturga qaytaradi.

`return`dan keyingi kod ishlamaydi:

```python
def test():
    return 1
    print("Bu chiqmaydi")
```

Yosh tekshirish:

```python
def tekshir(yosh):
    if yosh >= 18:
        return "Katta"
    return "Kichik"

print(tekshir(20))  # Katta
print(tekshir(10))  # Kichik
```

Sikl bilan:

```python
def sanash(n):
    for i in range(1, n + 1):
        print(i)

sanash(5)
```

## 6. Amaliy mashqlar

1. Ismingizni chiqaradigan funksiya yozing.
2. Yulduzchalar qatorini chiqaradigan funksiyani 3 marta chaqiring.
3. Ikki sonni ko'paytirib qaytaradigan funksiya yozing.
4. Son juft yoki toqligini aytadigan funksiya yozing.
5. Ikki sondan kattasini qaytaradigan funksiya yozing.
6. 1 dan n gacha yig'indini qaytaradigan funksiya yozing.
