# Kutubxona-Tizimi-
// 1. Kitoblar bazasi (Massiv ichida obyektlar)
let kutubxona = [
    { id: 1, nom: "O'tkan kunlar", muallif: "Abdulla Qodiriy", mavjud: true },
    { id: 2, nom: "Dunyoning ishlari", muallif: "O'tkir Hoshimov", mavjud: true },
    { id: 3, nom: "Yulduzli tunlar", muallif: "Pirimqul Qodirov", mavjud: false }
];

// 2. Yangi kitob qo'shish funksiyasi (push metodi)
function kitobQoshish(yangiNom, yangiMuallif) {
    let yangiKitob = {
        id: kutubxona.length + 1,
        nom: yangiNom,
        muallif: yangiMuallif,
        mavjud: true
    };
    kutubxona.push(yangiKitob);
    console.log(`✅ "${yangiNom}" kitobi kutubxonaga qo'shildi.`);
}

// 3. Barcha kitoblarni konsolga chiroyli chiqarish (forEach tsikli)
function kitoblarniKo'rsat() {
    console.log("\n--- Kutubxonadagi barcha kitoblar ---");
    kutubxona.forEach(kitob => {
        let holat = kitob.mavjud ? "Mavjud" : "Ijaraga berilgan";
        console.log(`${kitob.id}. "${kitob.nom}" - ${kitob.muallif} (${holat})`);
    });
}

// 4. Kitobni ijaraga olish funksiyasi (find metodi)
function kitobOlish(kitobNomi) {
    let topilganKitob = kutubxona.find(kitob => kitob.nom.toLowerCase() === kitobNomi.toLowerCase());

    if (topilganKitob) {
        if (topilganKitob.mavjud) {
            topilganKitob.mavjud = false;
            console.log(`\n📖 Marhamat, siz "${topilganKitob.nom}" kitobini oldingiz.`);
        } else {
            console.log(`\n❌ Kechirasiz, "${topilganKitob.nom}" kitobi hozir ijarada.`);
        }
    } else {
        console.log(`\n🔍 Afsuski, bizda "${kitobNomi}" nomli kitob topilmadi.`);
    }
}

// ---- TIZIMNI ISHLATIB KO'RISH ----

kitoblarniKo'rsat(); // Dastlabki holatni ko'rish

kitobQoshish("Sariq devni minib", "Xudoyberdi To'xtaboyev"); // Yangi kitob qo'shish

kitobOlish("O'tkan kunlar"); // Kitobni ijaraga olish

kitoblarniKo'rsat(); // O'zgargan holatni qayta tekshirish
// Kod namunasi: 1 dan 5 gacha sanash
for (let i = 1; i <= 5; i++) {
    console.log("Bu " + i + "-chi aylanish");
}

