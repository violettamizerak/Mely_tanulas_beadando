# 🍌 Banán érettségi állapotának osztályozása mélytanulással

> *Kép alapú gépi tanulási projekt az érettségi fázisok (`unripe` / `ripe` / `overripe`) automatikus felismerésére.*

---

## 🎯 1. Problémaválasztás

| Szempont | Leírás |
| :--- | :--- |
| 🍌 **Megoldandó probléma** | Egy banán képe alapján annak érettségi állapotának automatikus felismerése három kategóriába sorolva: `unripe` (éretlen), `ripe` (érett) és `overripe` (túlérett/romlott). |
| 📥 **Bemenet** | Egyetlen RGB kép (banánfotó). |
| 📤 **Elvárt kimenet** | A legvalószínűbb érettségi kategória és az osztályokra vonatkozó valószínűségek. |
| 🌍 **Gyakorlati jelentőség** | Segíthet az otthoni vagy bolti élelmiszer-selejtezésben, az élelmiszer-pazarlás csökkentésében, illetve egy egyszerű válogatórendszer alapötleteként szolgál. |
| 🗂️ **Tervezett adatforrások** | Nyilvánosan elérhető banán-/gyümölcs-/érettségi képadathalmazok, kiegészítve saját telefonos fotókkal (különböző megvilágításban és háttérrel). |
| 🧠 **Probléma típusa** | Többosztályos képklasszifikáció (3 osztály). |
| 📏 **Siker mérőszámai** | Accuracy, macro F1-score, osztályonkénti precision/recall/F1 és confusion matrix (külön figyelve az átmeneti állapotok közötti tévesztésekre). |

---

### 🍌 Érettségi osztályok áttekintése
- 🟢 **`unripe` (éretlen):** zöldes tónus, kevésbé érett állapot.
- 🟡 **`ripe` (érett):** tipikus sárga, fogyasztásra érett állapot.
- 🟤 **`overripe` (túlérett/romlott):** erősen barnás, foltos vagy túlérett állapot.
