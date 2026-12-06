# Görev defteri

Lider tutar. Her görev başında ve sonunda güncellenir. Durumlar: `beklemede` · `devam` · `bitti` · `kapsam dışı` · `iptal`.

| Kimlik | Başlık | Kaynak | Durum | Worktree | Sonuç / bulgu | Doğrulama |
|---|---|---|---|---|---|---|
| V8 | `/` içeren id ile trigger doğrulamasının atlanması | emulator | bitti (düzeltildi, commit `b4109fd` on `task/V8V9`, henüz `feat/android-iskelet`'e merge edilmedi) | /home/yeliz/coiffeur-agent-fix (task/V8V9) | `functions/index.js:47` `db.doc(...slots/${slotId})` slotId `x/y` için yol hatası veriyor; trigger transaction'ı çöküyor, randevu `BOOKED` kalıyor. Fiyat (`PRICE_MISMATCH`) ve slot kontrolleri atlanıyor. Kaynak: `functions/index.js:42-47` (id'lerde `/` kontrolü yok). | Kontrol randevusu (aynı yanlış fiyat, geçerli slot) → `REJECTED / PRICE_MISMATCH`; deney (`slotId: "x/y"`) → `BOOKED`, loglarda `Value for argument "documentPath" must point to a document... "shops/s1/barbers/b1/slots/x/y"`. |
| V9 | Geçmiş tarihli slot rezervasyonu | emulator | bitti (düzeltildi, commit `b4109fd` on `task/V8V9`) | /home/yeliz/coiffeur-agent-fix (task/V8V9) | Kurallarda (`firestore.rules:54-57`) ve trigger'da (`functions/index.js:64-67`) slot tarihine bakan kontrol yok. Müşteri 2020-01-01 tarihli boş slotu `isBooked: true` yapabiliyor, randevu `BOOKED` kalıyor. | `updateDoc` slot (`isBooked:true`) izinli; `setDoc` randevu (`date: 2020-01-01`) → `BOOKED`, `rejectReason` yok. |

## Notlar

- Birleştirme (kullanıcı devretti): `task/V8V9` → `feat/auth-resend-seed` (PR #2 ile merge edildi), tepe `cb6293e`. `main` PR #2 ve #3 ile birleştirildi (`962e37f`).

- Pilot: V8 ve V9 sırayla, aynı `emulator` kaynağı için. Doğrulayıcı her ikisini bağımsız kontrol eder.
- Pilot betiği: `/tmp/pilot-v8v9/tests/rules/pilot.mjs`, çalıştırma: `firebase emulators:exec --only firestore,functions --project demo-kuafor-pilot --config firebase.json "cd tests/rules && node pilot.mjs"` (JDK 17: `~/.jdks/jdk-17.0.21+9/bin`). Çıktı: `/tmp/pilot-v8v9/run1.log`.
- Harness dersi: worktree `main`'den açıldığı için `functions/` ve `tests/` yoktu; işçi tabanı kodun bulunduğu dal olmalı (bu pilotta `feat/android-iskelet`). Görev şablonuna "temel dal" alanı eklenmeli.
- Doğrulayıcı bağımsızlığı: bu pilotta doğrulayıcı ayrı bir ajan değil, lider tarafından yapıldı. Gerçek doğrulama için ayrı bir ajan çalıştırılmalı.
- Birleştirme kapısı için lider şu özeti hazırlar: görev, değişen dosyalar, kapsam kontrolü, bitiş ölçütü çıktısı, doğrulayıcı kararları.
