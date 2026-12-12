# Sesli dualar — yayın paketi

Uygulama bu içeriği GitHub `yesilkaya/ilimsehriData` deposundan okur. Çalışma zamanında Duas.org çağrılmaz.

```
ilimsehriData/sesli-dualar/
  index.json
  {id}/
    content.json
    timing.json   (varsa)
    audio.mp3     (varsa, duanın tamamı tek dosya)
```

Hazırlık:

```bash
python3 scripts/sesli_dualar/import_sesli_dualar.py
python3 scripts/sesli_dualar/import_sesli_dualar.py --id dua-ahad
python3 scripts/sesli_dualar/import_sesli_dualar.py --dry-run --all
```

Duas.org kayıtlarının yeniden yayımlanma izni bu depoda görünmüyor. Ses dosyaları pakete indirildi; public repoya ancak izin netleşince kopyalanmalıdır. Metin paketindeki `source` alanları ilk kaynağı saklar.
