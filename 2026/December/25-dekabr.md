# Bugun python dasturlash tilini o'ranish challangimizning 5-kuni

## Bugungi mavzumiz ** LOOPS **- YANI LOOPLAR

## 1. Sikl nima?

Sikl bir xil kodni bir necha marta takrorlaydi.

Python'da ikki xil sikl bor:

- `for`: necha marta takrorlash oldindan ma'lum bo'lsa.
- `while`: shart to'g'ri bo'lib turguncha takrorlash kerak bo'lsa.

Muhim: sikl qatori oxiriga `:` qo'yiladi, ichidagi kod esa 4 ta bo'sh joy bilan suriladi.

## 2. for sikli

```python
for i in range(5):
    print(i)
```

Natija: 0 1 2 3 4 (har biri alohida qatorda).

## 3. range() funksiyasi

- `range(5)`: 0, 1, 2, 3, 4
- `range(1, 6)`: 1, 2, 3, 4, 5
- `range(2, 11, 2)`: 2, 4, 6, 8, 10
- `range(5, 0, -1)`: 5, 4, 3, 2, 1

Tugash soni kirmaydi.

### Ko'paytirish jadvali

```python
son = int(input("Son kiriting: "))

for i in range(1, 11):
    print(son, "x", i, "=", son * i)
```

### 1 dan 100 gacha yig'indi

```python
yigindi = 0

for i in range(1, 101):
    yigindi = yigindi + i

print("Yig'indi:", yigindi)
```

### So'z harflari

```python
for harf in "Python":
    print(harf)
```

## 4. while sikli

```python
son = 1

while son <= 5:
    print(son)
    son = son + 1
```

`son = son + 1` unutilsa, sikl to'xtamaydi. To'xtatish: Ctrl + C.

### Parol so'rash

```python
parol = ""

while parol != "python123":
    parol = input("Parolni kiriting: ")

print("Xush kelibsiz!")
```

## 5. break va continue

`break` siklni to'xtatadi:

```python
for i in range(1, 10):
    if i == 5:
        break
    print(i)
```

Natija: 1, 2, 3, 4

`continue` joriy aylanishni o'tkazib yuboradi:

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

Natija: 1, 2, 4, 5

## 6. Sikl ichida sikl

```python
for i in range(1, 6):
    for j in range(i):
        print("*", end="")
    print()
```

Bu kod yulduzchalardan uchburchak chizadi.

## 7. Ko'p uchraydigan xatolar

1. `:` belgisini unutish.
2. Ichki kodni surmaslik.
3. `range(1, 10)` 10 ni ham oladi deb o'ylash.
4. `while` ichida o'zgaruvchini o'zgartirmaslik.

## 8. Mashqlar

1. 1 dan 20 gacha sonlarni chiqaring.
2. 1 dan 50 gacha juft sonlarni chiqaring.
3. Kiritilgan n gacha sonlar yig'indisini toping.
4. 10 dan 1 gacha teskari sanang va "Start!" deb yozing.
5. 0 kiritilguncha son so'rang va yig'indisini chiqaring.
