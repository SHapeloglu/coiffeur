# Görev defteri

Lider tutar. Her görev başında ve sonunda güncellenir. Durumlar: `beklemede` · `devam` · `bitti` · `kapsam dışı` · `iptal`.

| Kimlik | Başlık | Kaynak | Durum | Worktree | Sonuç / bulgu | Doğrulama |
|---|---|---|---|---|---|---|
| V8 | `/` içeren id ile trigger doğrulamasının atlanması | emulator | beklemede | — | — | — |
| V9 | Geçmiş tarihli slot rezervasyonu | emulator | beklemede | — | — | — |

## Notlar

- Pilot: V8 ve V9 sırayla, aynı `emulator` kaynağı için. Doğrulayıcı her ikisini bağımsız kontrol eder.
- Birleştirme kapısı için lider şu özeti hazırlar: görev, değişen dosyalar, kapsam kontrolü, bitiş ölçütü çıktısı, doğrulayıcı kararları.
