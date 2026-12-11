# Cevşen-i Kebîr (Sesli) — yayın paketi

Uygulama bu içeriği GitHub `yesilkaya/ilimsehriData` deposundan okur.

## Hedef yol (sürümlü klasör)

```
ilimsehriData/
  cevsen-kebir-sesli/
    v1/
      manifest.json
      metin.json
      audio/
        001.mp3 … 100.mp3
```

Toplam boyut yaklaşık **17.5 MiB**. Mevcut yayın yapısı (`raw.githubusercontent.com/.../main/...`) ile uyumlu sürümlü klasör kullanıldı; GitHub Release gerekmez.

Uygulama ayarı: `CevsenKebirSesliConfig.contentBaseUrl`  
→ `https://raw.githubusercontent.com/yesilkaya/ilimsehriData/main`

Örnek ses URL:  
`{contentBaseUrl}/cevsen-kebir-sesli/v1/audio/001.mp3`

## Üretim

```bash
cd scripts/cevsen_kebir_sesli
python3 build_cevsen_kebir_sesli.py --dry-run \
  --text-json dua-jawshan-kabeer.json \
  --timing-json dua-jawshan-kabeer-timing.json \
  --audio-source .cache/dua-jawshan-kabeer-halwachi.mp3

python3 build_cevsen_kebir_sesli.py \
  --text-json dua-jawshan-kabeer.json \
  --timing-json dua-jawshan-kabeer-timing.json \
  --audio-source .cache/dua-jawshan-kabeer-halwachi.mp3 \
  --out ../../content/cevsen-kebir-sesli/v1
```

Kesim düzeltmesi: `--override 1:2.719:63.888`

## Yükleme (izin + repo teyidinden sonra)

Halwachi kaydının yeniden yayımlanma izni ve hedef repo teyidi olmadan push/release yapılmamalıdır.

```bash
# ilimsehriData klonunda:
cp -R /path/to/ilimsehriV3/content/cevsen-kebir-sesli ./
git add cevsen-kebir-sesli/v1
git commit -m "Add Cevşen-i Kebîr (Sesli) v1 content (Halwachi)"
git push origin main
```

Kaynak duas.org adresleri yalnızca hazırlık scriptinde ve `manifest.source` alanında tutulur; uygulama runtime’da duas.org kullanmaz.
