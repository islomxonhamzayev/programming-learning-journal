1Matematik operatorlarni o‘rganish
2Taqqoslash operatorlarini o‘rganish
3Mantiqiy operatorlarni o‘rganish
4Qiymat berish operatorlarini o‘rganish
5Har bir operatorni kodda sinash6
Oddiy kalkulyator yaratish
# Bugun python dasturlash tilini o'rganish challangemizning 3-kuni.
Python dasturlash tilida asosiy matematik (arifmetik) operatorlar 7 ta: +, -, *, /, //, % va ** — ular sonlar ustida qo‘shish, ayirish, ko‘paytirish, bo‘lish, darajaga oshirish va qoldiq olish amallarini bajaradi.

Asosiy arifmetik operatorlar


Operator	Vazifasi	                     Misol (a = 15, b = 4)	       Natija
+       	Qo‘shish	                     a + b	                       19
-	        Ayirish	                         a - b	                       11
*           Ko‘paytirish	                 a * b	                       60
/	        Oddiy bo‘lish (kasr natija)	     a / b	                       3.75
//	        Butun qismli bo‘lish	         a // b	                       3
%	        Bo‘linma qoldig‘i	             a % b	                       3
**	        Darajaga oshirish	             a ** b	                       
Qisqartma o‘zlashtirish operatorlari

Hisob-kitobni o‘zgaruvchining o‘ziga saqlashda ko‘pincha qisqa shakllar ishlatiladi:
python
```
hisob = 100
hisob += 50   # hisob = hisob + 50 -> 150
hisob -= 20   # hisob = hisob - 20 -> 130
hisob *= 2    # 260
hisob //= 10  # 26
```
Muhim jihatlar

 / va // farqi: 
 / har doim suzuvchi nuqtali (float) son qaytaradi, // esa bo‘linmaning butun qismini oladi.
 Amallar tartibi: Qavslar () eng ustuvor, keyin **, undan keyin *, /, //, %, eng oxirida + va - bajariladi.
 Murakkab matematika: Ildiz, logarifm yoki trigonometrik funksiyalar kerak bo‘lsa, math moduli ishlatiladi (masalan, math.sqrt(), math.pi


    Python dasturlash tilida taqqoslash amallari (operatorlari) ikki qiymatni o‘zaro solishtirish uchun ishlatiladi va natija har doim mantiqiy qiymat — True (rost) yoki False (yolg‘on) ko‘rinishida qayta.

    
Operator	Nomi	           Vazifasi	                                              Misol (a = 10, b = 5)  	Natija
==	        Teng	           Ikkala qiymat o‘zaro tengligini tekshiradi	          a == b	                False
!=	        Teng emas	       Qiymatlar bir-biriga teng emasligini tekshiradi	      a != b	                True
>	        Katta              Chap qiymat 
                               o‘ng qiymatdan kattaligini tekshiradi	              a > b	                    True
<	        Kichik	           Chap qiymat o‘ng qiymatdan kichikligini tekshiradi	  a < b	                    False
>=	        Katta yoki teng	   Chap qiymat o‘ngidan katta yoki tengligini tekshiradi  a >= 10	                True
<=	        Kichik yoki teng   Chap qiymat o‘ngidan kichik yoki tengligini            b <= 3                    False
                               tekshiradi	                                          

    Amaliy kod misollari

Sonlarni taqqoslash. Oddiy matematik tekshiruvlar:python
```
x = 15
y = 20

print(x == y)  # False (15 teng emas 20 ga)
print(x != y)  # True (15 teng emas 20 ga — bu rost)
print(x < y)   # True (15 kichik 20 dan)
```

    Shart operatorlari (if-else) bilan qo‘llash. Taqqoslash amallari asosan dasturda qaror qabul qilish uchun ishlatiladi:python
    yosh = 18
```
if yosh >= 18:
    print("Kirish mumkin")
else:
    print("Kirish taqiqlanadi")
```
### Kichik eslatma qilib o'taman. = va == bular ikkisining biroz farqi bor:
 = bu o'zgaruvchiga qiymat berish uchun ishlatiladi.
 == esa ikkita ishtirokchining aynan teng yoki teng emasligini aniqlash uchun ishlatiladi.


    Python dasturlash tilida mantiqiy operatorlar (and, or, not) bir nechta shartlarni o‘zaro birlashtirish yoki shart natijasini teskarisiga o‘zgartirish uchun ishlatiladi. Ular taqqoslash operatorlari bilan birgalikda dastur mantiqini qurishda asosiy rol o‘ynaydi.

1. Asosiy mantiqiy operatorlar


Operator	Ma'nosi	  Qanday ishlaydi?	                                         Misol (x = 10)	      Natija
and	        VA	      Ikkala shart ham True bo‘lsagina True qaytaradi.	         x > 5 and x < 15	  True
or	        YOKI	  Shartlardan kamida bittasi True bo‘lsa, True qaytaradi.	 x > 20 or x == 10	  True
not	        EMAS	  Mantiqiy natijani teskarisiga (True → False) aylantiradi.	 not(x == 10)	      False

Amaliy misol:

```
yosh = 20
guvohnoma = True

if yosh >= 18 and guvohnoma == True:
    print("Mashina haydash mumkin")
else:
    print("Ruxsat yo'q")
```
### Bugun o'zim uchun kichik bir amaliy mashq bajarmoqchiman, yani, shu uch kun o'rgangan malumotlarimdan foyldalanib kichik bir dastur kodini yozmoqchiman. Masala quyidagicha: Talabalar odatda eng ko'p hisoblaydigan narsa bu albatta ularning GPA balidir. Biz uni atiga ikkita fan bahosi kesimida ko'rib chiqamiz.

```
ism = input("Ismingizni kiriting: ")
yosh = int(input("Yoshingizni kiriting: "))
birichi_baho = float(input("Birinchi bahoni kiriting: "))
ikkichi_baho = float(input("Ikkinchi bahoni kiriting: "))
gpa = (birichi_baho + ikkichi_baho) / 2
print(f"{ism}, sizning GPA'ingiz: {gpa:.2f}")
```
 

