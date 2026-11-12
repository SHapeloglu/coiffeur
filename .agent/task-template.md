# Görev şablonu

Lider her işçiye bu biçimde görev verir. Eksik alan varsa işçi başlamaz.

```markdown
## Görev <kimlik>: <kısa başlık>

- **Kaynak etiketi:** none | emulator | gradle | scratch
- **Worktree:** /home/yeliz/coiffeur-agent-<kimlik> (lider açar, `git worktree add -b task/<kimlik> <temel>`)
- **Okunabilir yollar:** <glob listesi>
- **Yazılabilir yollar:** <glob listesi; boşsa salt okuma görevi>
- **İzinli komutlar:** <tam komutlar; örn. `node --test`, `firebase emulators:exec ...`>
- **Girdi:** <iddia / bulgu kimlikleri>
- **Çıktı:** `finding-template.md` biçiminde bulgu listesi, ya da değişiklik + commit'siz diff
- **Bitiş ölçütü:** <ölçülebilir; örn. "rules testi 28/28, emülatör trigger 7/7">
- **Kapsam dışı:** kapsam dışı bir şey gerekirse işi durdur, "kapsam dışı: <ne>" yaz, bitir.
```

## Kurallar

- İşçi yazılabilir yollar dışına hiçbir şey yazmaz; geçici dosyalar scratch klasörüne gider.
- İşçi commit yapmaz; değişikliği çalışma ağacında bırakır. Commit'i lider, birleştirme onayından sonra yapar.
- İşçi push, PR, deploy, `main` işlemi yapmaz.
- İşçi kendi "geçti" ifadesini kanıt saymaz; bitiş ölçütünün komut çıktısını raporun içine koyar.
