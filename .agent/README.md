# .agent — çok ajanlı çalışma düzeni

Bu klasör, lider + işçi + doğrulayıcı düzeninin kurallarını ve durumunu tutar.
Durum bağlamda değil dosyada tutulur: bir ajan kesilirse işi bu dosyalardan devam ettirilir.

## Roller

| Rol | Ne yapar | Ne yapmaz |
|---|---|---|
| Lider | Görevi parçalar, `ledger.md`'yi tutar, işçileri başlatır, sonuçları toplar, birleştirme kapısını sunar | Kod yazmaz, bulguyu kendi doğrulamaz |
| İşçi | Tek bir görevi kendi worktree'sinde yapar, değişikliği commit'siz bırakır, bulguları `finding-template.md` biçiminde yazar | Kapsam dışına yazmaz, görev bitince birleştirmez, push/deploy yapmaz |
| Doğrulayıcı | Bir bulguyu işçinin gerekçesine bakmadan yeniden kontrol eder: dosyayı kendisi okur, mümkünse yeniden üretir | İşçinin bulgusunu düzeltmez, kanıtsız bulguyu kabul etmez |

## Kapılar

1. **Birleştirme kapısı (onay gerekir):** `main`'e giren her değişiklik için lider sonucu özetler, kullanıcı onaylar.
2. **Dış etki kapısı (onay gerekir):** push, PR, Firebase deploy, repo dışı dosya silme, sudo, `main` üzerinde işlem. Hiçbir işçinin kapsamında değildir.
3. **Ara adımlar:** kapsam içinde onay istenmez.

## Kapsam (her görevde zorunlu)

Her görev metni `task-template.md` biçiminde şunları açıkça yazar:
- **Okunabilir yollar**
- **Yazılabilir yollar** (bunların dışına yazılmaz)
- **İzinli komutlar**
- **Bitiş ölçütü**

Kapsam iki katmanla zorlanır:
- `.claude/settings.json` statik taban çizgisidir: her ajan için geçerli izin/yasak listesi.
- Görevin yazılabilir yolları dinamiktir: lider, birleştirmeden önce değişen dosya listesini görev kapsamıyla karşılaştırır. Dışarı çıkan değişiklik reddedilir.

Settings dosyası görev bazlı yol kapsamını ifade edemez; bu yüzden ikinci kontrol zorunludur.

## Bulgu kuralları

- Her bulgu: dosya, satır, satırın birebir alıntısı, yeniden üretim komutu ya da okuma adımı.
- Doğrulayıcı dosyayı kendisi açar, alıntıyı işçinin metninden değil kaynaktan kontrol eder.
- Kanıtı olmayan bulgu "hipotez" olarak işaretlenir ve birleştirme özetinde ayrı başlıkta görünür.

## Kaynak çakışmaları

Şu kaynaklar aynı anda yalnızca bir görev tarafından kullanılır (`ledger.md`'de `kaynak` sütunu):
- `emulator`: Firestore 8080, Functions 5001 portları
- `gradle`: Gradle önbelleği ve Android build
- `scratch`: ortak scratch klasörü

Aynı etiketli görevler sıraya konur.

## Kesinti sonrası

- Lider her görev başında `ledger.md`'yi okur, "devam ediyor" durumundaki görevleri kontrol eder.
- Bitmemiş işçi worktree'si silinir, görev `beklemede`ye döner ve yeniden başlatılır.
- Gradle önbelleğinde sıfır baytlık `metadata.bin` görülürse ilgili dizin silinir (bkz. oturum notları).
