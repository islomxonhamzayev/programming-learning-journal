# Day 2. Bu biz python dasturlash tilini o'rganish challangimizning ikkinchi kuni va bugun biz dasturlashga ilk qadamni qo'yamiz.
# Bugun biz o'rganadigan mavzularimiz
1. Variables (O‘zgaruvchilar)
- O‘zgaruvchi nima?
- O‘zgaruvchilar nima uchun kerak?
- O‘zgaruvchiga qiymat berish.
- O‘zgaruvchilarni nomlash qoidalari.
2. Data Types (Ma'lumot turlari)
- int — butun sonlar.
- float — o‘nli sonlar.
- str — matnlar.
- bool — mantiqiy qiymatlar.
3. Input and Output
- print() — ma'lumot chiqarish.
- input() — foydalanuvchidan ma'lumot olish.
# Variables(O'zgaruvchilar)
	O'zgaruvchilar hamma dasturlash tillarida uchraydi va nazariy jihatdan ularning sintaksisi bir xildir. Umuman olganda o'zgaruvchilar o'zlarida malumotlar saqlovchi va vaqti kelganda ularning qiymatini o'zgartiruchi belgilardir.

Tasavvur qilaylik, stolda uchta quti bor:
- Birinchi qutida kitoblar turibdi.
- Ikkinchi qutida daftarlar turibdi.
- Uchinchi qutida ruchkalar turibdi.
Har bir qutining nomi bor. Shu nom orqali uning ichidagi narsani topish mumkin.

Dasturlashda ham shunga o‘xshash. Biz ma'lumotga nom beramiz va undan keyinchalik foydalanamiz.

```py
name = "Qo'zivoy"
age = 21
```

Bu yerda:
name - o'zgaruvchi.
Qo'zivoy - o'zgaruvchining qiymati.
age - o'zgaruvchi.
21 - o'zgaruvchining qiymati.

	O‘zgaruvchilar ma'lumotlarni saqlash, qayta ishlash va ulardan takroran foydalanish imkonini beradi.

Masalan, o‘zgaruvchisiz:


```
print("Islomxon")
print("Islomxon")
print("Islomxon")
```
O‘zgaruvchi bilan:

```
name = "Islomxon"

print(name)
print(name)
print(name)
```
Ikkinchi usul anchagina qulayroq. Chunki ismni o‘zgartirish kerak bo‘lsa, faqat bir joyni o‘zgartiramiz.

O‘zgaruvchilar yordamida hisob-kitob ham qilish mumkin:
```
a = 10
b = 20

result = a + b

print(result)
```
Natija: 30

	O'zgaruvchilarga qiymat berish un uni hsunchaki kerakli qiymatga tengligni ko'rsatish kerak xolos.


2. Data Types — Ma'lumot turlari
# Ma'lumot turi o'zi nima?
Dasturlashda har qanday ma'lumot biror turga ega bo‘ladi. Yani biz ma'lumotlarni ham guruhlarga ajratamiz va bu o'zgaruvchilar bilan ishlaytoganda ham juda foydali bo'ladi.

Masalan:
- 25 — butun son.
- 3.14 — o‘nli son.
- "Salom" — matn.
- True — mantiqiy qiymat.
Ma'lumot turi kompyuterga qiymat qanday turdagi ma'lumot ekanini bildiradi.

Python'da ma'lumot turini type() funksiyasi yordamida aniqlash mumkin.
 Masalan:
 ```
 a = input("bu yerga o'zgaruvchi teng bo'lgan ma'lumotni kiritasiz")
 print(type(a))
 ```
 ```
print(type(25))
print(type(3.14))
print(type("Salom"))
print(type(True))
```
Natija:
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>

  Python dasturlash tilida malumotlar asosan 4 ta tipga bo'linadi:
  int - butun sonlar(kasr qismi bo'lmagan).
  float - haqiqiy sonla(butun va kasr qisimli sonlar). Haqiqiy sonlarga butun sonlar ham kiradi.
  str(string) - satrli malumotlar tipi. Hattoki raqami malumotlar ham satrli ko'rinishda ifodalanishi va foydalanilishi mumkin.
  bool(boolean) - bu ma'lumotlarning mantiqiy sinfi bo'lib u shunchaki rost - true yoki yolg'on - false qiymatlarini qabul qiladi.
Bu bajarilayotgan amalning qiymati rost(true) yoki yolg'on(false) bo'lganda qandaydur funksiya yoki amal bajarilishi uchun kerakli.
```
is_student = True
is_married = False

print(is_student)
print(is_married)
```
Natija:
>True
>False
3. Input and Output — Ma'lumot kiritish va chiqarish
Biz birinchi kungi journalimizda output ni bir qator ko'rib o'tgan edik, yani, print operatorini.
Dastur foydalanuvchi bilan muloqot qilishi uchun ikkita muhim imkoniyatga ega bo‘lishi kerak:
- Foydalanuvchiga ma'lumot ko‘rsatish.
- Foydalanuvchidan ma'lumot qabul qilish.
Python'da buning uchun print() va input() funksiyalari ishlatiladi.
```
name = "Ali"
age = 20

print(name)
print(age)
```
Natija:
Ali
20f-string bilan chiqarish

Python'da matn ichiga o‘zgaruvchilar qiymatini joylashtirishning qulay usuli mavjud. U f-string deyiladi.
```
name = "Ali"
age = 20

print(f"Mening ismim {name}, yoshim {age} da.")
```


Natija:
Mening ismim Ali, yoshim 20 da.

Yana bir muhim jihatni aytib o'tishimiz kerak, input faqat str malumotlani qaytaradi. Yani siz input ichiga qanday malumot kiritishingizdan qat'iy nazar u bu qiymatlarni matinli malumot o'rnida qabul qiladi.

