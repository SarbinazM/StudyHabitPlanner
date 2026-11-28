<div align="center">

# 📚 StudyHabitPlanner

**Kunlik o‘quv rejasi, darslar va foydali odatlar nazoratchisi**  
*Kotlin • OOP • Interactive CLI • File Persistence*

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![OOP](https://img.shields.io/badge/OOP-Design-00A86B?style=for-the-badge)
![CLI](https://img.shields.io/badge/Console-Interactive-2563EB?style=for-the-badge)

</div>

---

## 🎯 Loyiha maqsadi
**StudyHabitPlanner** — o‘quvchi va talabalarga kunlik o‘qish rejasini tuzish, bajarilgan darslar va foydali odatlar bo‘yicha ball hamda vaqt hisobini yuritish, shuningdek ma’lumotlarni `study_planner_data.txt` faylida saqlab borishga yordam beradigan konsol dasturi.

---

## ✨ Asosiy imkoniyatlar

| Imkoniyat | Tavsifi |
| :--- | :--- |
| **Dars va odat qo‘shish** | Yangi dars (`CoreLesson`) yoki seriyali odat (`BonusHabit`) qo‘shish |
| **Holatni yangilash** | Dars ID raqami orqali uni **Bajarildi** holatiga o‘tkazish |
| **Yo‘nalish bo‘yicha filtr** | `Kotlin dasturlash`, `Veb dasturlash`, `Ingliz tili`, `Kitob o'qish`, `Amaliy mashq` bo‘yicha ajratib ko‘rish |
| **Kunlik hisobot** | Kunlik maqsad foizi, bajarilgan vaqt va jami ballni chiqarish |
| **Faylga saqlash** | Barcha yozuvlarni `study_planner_data.txt` fayliga yozish va qayta yuklash |

---

## 🧱 OOP arxitekturasi
* `ActivityType` (`enum class`) — o‘quv va mashg‘ulot yo‘nalishlari
* `StudyTask` (`abstract class`) — umumiy baza klass (`effectivePoints()`, `serialize()`, `open fun info()`, `protected fun formatDuration()`)
* `CoreLesson` & `BonusHabit` (`class`) — meros olish va `override` orqali ball hamda matn formatini belgilaydi
* `StudyPlanner` (`class`) — `private val tasks` ro‘yxatini boshqaradi, hisobot chiqaradi va fayl bilan ishlaydi

---

## 🖥️ Konsol menyu va hisobot namunasi

```text
--- STUDY HABIT PLANNER MENYU ---
1. Yangi dars qo'shish
2. Yangi odat qo'shish
3. Darsni 'Bajarildi' deb belgilash
4. Yo'nalish bo'yicha darslarni ko'rish
5. Kunlik hisobotni ko'rish
6. Faylga saqlash
7. Fayldan qayta yuklash
0. Saqlab chiqish
