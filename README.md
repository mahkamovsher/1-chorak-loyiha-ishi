# 🧮 Kalkulyator (`kol.fprg`)

**Flowgorithm (v4.2)** dasturida yaratilgan oddiy va interaktiv arifmetik kalkulyator algoritmi. Foydalanuvchi ikkita haqiqiy son (`a` va `b`) hamda bajariladigan arifmetik amalni (`+`, `-`, `*`, `/`) kiritadi va dastur natijani hisoblab chiqaradi.

---

## ✨ Imkoniyatlar

* **4 ta asosiy arifmetik amal:** qo‘shish (`+`), ayirish (`-`), ko‘paytirish (`*`) va bo‘lish (`/`).
* **Haqiqiy sonlar bilan ishlash:** butun va kasr sonlarni qo‘llab-quvvatlaydi (`Real` turi).
* **Nolga bo‘lishdan himoya:** maxraj (`b`) `0` ga teng bo‘lsa, `"Sonni 0 ga bolib bolmaydi!"` ogohlantirishi chiqariladi.
* **Kiritilgan amalni tekshirish:** amal `+`, `-`, `*` yoki `/` bo‘lmasa, sikl ishga tushadi.

---

## 🧠 Algoritm mantiqi

1. `a`, `b` va `n` o‘zgaruvchilari `Real` turida, `amal` o‘zgaruvchisi esa `String` turida e’lon qilinadi.
2. Foydalanuvchidan ketma-ket `A` son, `B` son va `amal` kiritish so‘raladi.
3. `amal` qiymati `+`, `-`, `*` yoki `/` ekanligi tekshiriladi:
   * **`+`** bo‘lsa → `n = a + b`
   * **`-`** bo‘lsa → `n = a - b`
   * **`*`** bo‘lsa → `n = a * b`
   * **`/`** bo‘lsa → agar `b == 0` bo‘lsa xabar chiqariladi, aks holda `n = a / b`
4. Hisoblangan `n` natija ekranga chiqariladi.

---

## 🚀 Ishga tushirish

1. Kompyuteringizda **Flowgorithm** dasturi o‘rnatilganligiga ishonch hosil qiling (`fileversion="4.2"` formatiga mos).
2. Repozitoriyadagi `.fprg` faylni yuklab oling yoki klonlang:
   ```bash
   git clone <repozitoriya-havolasi>
