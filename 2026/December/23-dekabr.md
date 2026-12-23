# Day 4. Python — Shart operatorlari (Conditional Statements)

Bugun Python dasturlash tilini o‘rganish bo‘yicha to‘rtinchi kunimiz. Ushbu darsda dasturga qaror qabul qilishni o‘rgatadigan shart operatorlarini o‘rganamiz.

## 1. Shart operatorlari nima?

Shart operatorlari (Conditional Statements) dasturga ma'lum shartlar asosida qaror qabul qilish imkonini beradi.

Ya'ni dastur shartning rost (True) yoki yolg‘on (False) ekanligiga qarab turli buyruqlarni bajaradi.

Python tilida asosiy uchta shart operatori mavjud:

- `if` — agar;
- `elif` — aks holda, agar;
- `else` — aks holda.

## 2. if operatori

`if` operatori berilgan shart rost bo‘lganda kod blokini bajaradi.

Misol:

```python
age = 18

if age >= 18:
    print("Siz voyaga yetgansiz")
```

Tushuntirish:

- `age = 18` — o‘zgaruvchiga 18 qiymatini berdik.
- `if age >= 18` — yosh 18 yoki undan katta ekanligini tekshirdik.
- `print()` — shart rost bo‘lsa, xabar chiqaradi.

Natija:

```text
Siz voyaga yetgansiz
```

## 3. else operatori

`else` operatori `if` dagi shart yolg‘on bo‘lganda bajariladi.

Misol:

```python
age = 16

if age >= 18:
    print("Siz voyaga yetgansiz")
else:
    print("Siz hali voyaga yetmagansiz")
```

Natija:

```text
Siz hali voyaga yetmagansiz
```

Bu yerda yosh 18 dan kichik bo‘lgani uchun `else` bloki bajarildi.

## 4. elif operatori

`elif` bir nechta shartlarni ketma-ket tekshirish uchun ishlatiladi.

Misol:

```python
score = 75

if score >= 90:
    print("Baho: A")
elif score >= 80:
    print("Baho: B")
elif score >= 70:
    print("Baho: C")
else:
    print("Baho: F")
```

Natija:

```text
Baho: C
```

Python shartlarni yuqoridan pastga qarab tekshiradi va birinchi rost bo‘lgan shartning kodini bajaradi.

## 5. Ichma-ich shart operatorlari (Nested If)

Bir `if` operatorining ichida yana boshqa `if` operatoridan foydalanish mumkin. Bu Nested If deyiladi.

Misol:

```python
age = 20
has_ticket = True

if age >= 18:
    if has_ticket:
        print("Kirishga ruxsat berildi")
    else:
        print("Sizga chipta kerak")
else:
    print("Yoshingiz yetarli emas")
```

Natija:

```text
Kirishga ruxsat berildi
```

Bunday usul bir nechta bog‘liq shartlarni tekshirishda foydali.

## 6. Shart operatorlarida mantiqiy amallar

Mantiqiy operatorlar (Logical Operators) bir nechta shartlarni birlashtirish imkonini beradi.

Python tilida uchta asosiy mantiqiy operator mavjud:

- `and` — ikkala shart ham rost bo‘lishi kerak.
- `or` — shartlardan kamida bittasi rost bo‘lishi kerak.
- `not` — mantiqiy qiymatni teskarisiga o‘zgartiradi.

**and operatoriga misol:**

```python
age = 20
has_id = True

if age >= 18 and has_id:
    print("Kirishga ruxsat berildi")
else:
    print("Kirish rad etildi")
```

**or operatoriga misol:**

```python
day = "Saturday"

if day == "Saturday" or day == "Sunday":
    print("Bugun dam olish kuni")
```

**not operatoriga misol:**

```python
is_raining = False

if not is_raining:
    print("Tashqariga chiqish mumkin")
```

## 7. Taqqoslash operatorlari (Comparison Operators)

Taqqoslash operatorlari qiymatlarni bir-biri bilan solishtirish uchun ishlatiladi.

| Operator | Ma'nosi |
|---|---|
| `==` | Teng |
| `!=` | Teng emas |
| `>` | Katta |
| `<` | Kichik |
| `>=` | Katta yoki teng |
| `<=` | Kichik yoki teng |

Misol:

```python
number = 10

if number != 0:
    print("Son nolga teng emas")
```

## 8. Indentation — kodning ichki joylashuvi

Indentation — kod satrining boshidan bo‘sh joy qoldirib yozishdir.

Python qaysi buyruq qaysi kod blokiga tegishli ekanligini aniqlash uchun indentation'dan foydalanadi.

Misol:

```python
age = 20

if age >= 18:
    print("Voyaga yetgan")
    print("Kirishga ruxsat")
```

Muhim qoidalar:

- Har bir yangi ichki blok uchun odatda 4 ta bo‘sh joy ishlatiladi.
- `if`, `elif`, `else` dan keyin ikki nuqta (`:`) qo‘yiladi.
- Kodlar tegishli blok ichida yozilishi kerak.
- Noto‘g‘ri joylashuv `IndentationError` xatosiga sabab bo‘lishi mumkin.

## 9. Ko‘p uchraydigan xatolar

**1-xato: `=` va `==` ni adashtirish.**

Noto‘g‘ri:

```python
if age = 18:
    print("To'g'ri")
```

To‘g‘ri:

```python
if age == 18:
    print("To'g'ri")
```

`=` qiymat berish uchun, `==` esa tenglikni tekshirish uchun ishlatiladi.

**2-xato: Ikki nuqtani unutish.**

Noto‘g‘ri:

```python
if age >= 18
    print("Voyaga yetgan")
```

To‘g‘ri:

```python
if age >= 18:
    print("Voyaga yetgan")
```

**3-xato: Indentation'ni noto‘g‘ri ishlatish.**

Noto‘g‘ri:

```python
if age >= 18:
print("Voyaga yetgan")
```

To‘g‘ri:

```python
if age >= 18:
    print("Voyaga yetgan")
```

## 10. Mini loyiha: Talabaning bahosini aniqlash (Student Grade Calculator)

Ushbu dastur foydalanuvchidan ball qabul qiladi va unga mos bahoni chiqaradi.

```python
score = int(input("Ballingizni kiriting: "))

if score >= 90 and score <= 100:
    print("Baho: A")
elif score >= 80:
    print("Baho: B")
elif score >= 70:
    print("Baho: C")
elif score >= 60:
    print("Baho: D")
elif score >= 0:
    print("Baho: F")
else:
    print("Noto'g'ri ball kiritildi")
```

Eslatma: Bu dasturda 100 dan yuqori ball uchun ham alohida tekshiruv qo‘shish kerak. Masalan, `score > 100` shartini tekshirish mumkin.

## 11. Bugungi dars xulosasi

Bugun quyidagi mavzularni o‘rgandik:

1. Shart operatorlari (Conditional Statements).
2. `if` operatori.
3. `else` operatori.
4. `elif` operatori.
5. Ichma-ich shartlar (Nested If).
6. Mantiqiy operatorlar (Logical Operators).
7. Taqqoslash operatorlari (Comparison Operators).
8. Indentation — kodning ichki joylashuvi.
9. Shart operatorlarida ko‘p uchraydigan xatolar.

Shart operatorlari dasturlashning eng muhim qismlaridan biridir. Ular dasturga turli vaziyatlarda qaror qabul qilish va mos ravishda harakat qilish imkonini beradi.

**Keyingi dars: Python sikllari (Loops) — `for` va `while`.**
