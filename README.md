# Sement zavodi xarajatlari

Yillik reja, oylik fakt, pul oqimi va birjaga tayyorgarlik. Dastur `index.html` faylida, animatsiya kutubxonalari (GSAP, Lenis) `lib` papkasida. Papkani to'liq saqlang. `index.html`ni kompyuterda ikki marta bosib ham ochish mumkin.

## GitHub'da havola orqali ochish (ixtiyoriy)

Bepul tarifda GitHub Pages faqat ochiq (Public) repozitoriyda ishlaydi.

1. **Settings → Pages → Source** bo'limida **GitHub Actions**ni tanlang.
2. **Actions → Dashbordni joylash → Run workflow**ni bosing. Sahifani yangilash uchun shu tugmani qayta bosing.

## Parol

Sahifa parol bilan ochiladi. Raqamlar `index.html` ichida shifrlangan (AES-256), parolsiz o'qilmaydi. Parolni bu repozitoriyga yozmang.

## Ma'lumot qayerda saqlanadi

Sahifada kiritilgan o'zgarishlar faqat siz ochgan brauzerda turadi. Ular repozitoriyga yozilmaydi va boshqa qurilmada ko'rinmaydi. «Zaxira nusxa» tugmasi JSON fayl beradi, «Nusxadan tiklash» uni boshqa qurilmada ochadi. JSON fayl shifrlanmagan, uni ochiq repozitoriyga qo'ymang.
