# Bulgu şablonu

Her bulgu bu biçimde yazılır. Eksik alan olan bulgu doğrulayıcıya gitmeden "hipotez" sayılır.

```markdown
### <kimlik>: <tek satırlık iddia>

- **Dosya:** `<repo-göreli yol>`
- **Satır:** <başlangıç>-<bitiş>
- **Alıntı (birebir):**
  ```
  <kaynaktan kopyalanmış satırlar>
  ```
- **Etki:** <hangi girdi, hangi çıktı; tek cümle>
- **Yeniden üretim:** <komut ya da adımlar; çalıştırıldıysa çıktının özeti>
- **Kanıt seviyesi:** kaynak okundu | yeniden üretildi | varsayım
```

## Doğrulayıcı kararı

```markdown
- **Karar:** doğrulandı | reddedildi | doğrulanamadı
- **Gerekçe:** <doğrulayıcının kendi okuması; işçinin metnine atıf yok>
- **Doğrulayıcı kanıtı:** <dosya:satır, komut çıktısı>
```

Karar "reddedildi" ise gerekçe zorunludur. "doğrulanamadı" birleştirme özetinde ayrı başlıkta listelenir.
