# Akademik Teşvik Becerisi

Devlet üniversitelerindeki öğretim elemanlarının akademik teşvik başvuru dosyasını bir yapay zekâ ajanıyla hazırlaması için kurallar, iş akışı ve şablonlar.

Ajan; yayın ve atıfları tarar, puanı hesaplar, kanıt klasörlerini, tabloları ve eksik listesini hazırlar. YÖKSİS girişi, imza ve başvuru sizde kalır.

> **Resmî bir kaynak değildir.** Kurallar en son 30.12.2026'da kontrol edildi. Güncel Yönetmelik ve üniversitenizin duyurusu önceliklidir; beyanın sorumluluğu başvuru sahibindedir. İş akışı bir mühendislik (A1) dosyasından çıktı; diğer alanların kuralları Yönetmelikten yazıldı, gerçek dosyayla denenmedi.

## Kurulum

**Claude Code:** `akademik-tesvik` klasörünü `~/.claude/skills/` içine kopyalayın (Windows: `C:\Users\<ad>\.claude\skills\`).

**Claude (web ve masaüstü):** `akademik-tesvik` klasörünü zip yapın ve ayarların beceriler (Skills) bölümünden yükleyin.

**Diğer ajanlar (ChatGPT, Gemini vb.):** `SKILL.md` ile `references`, `assets` ve `ornek` içindeki dosyaları projeye ya da sohbete yükleyip "SKILL.md dosyasındaki iş akışını uygula" deyin.

### Gereksinimler
- **Tam metin indirme için Chrome eklentisi:** Ajanın makalelerin tam metinlerini internetten indirebilmesi için ChatGPT ya da Claude'un Chrome eklentisi kurulu ve bağlı olmalıdır. Eklenti yoksa PDF'leri kendiniz indirip klasöre koyarsınız; ajan kalan işi yapar.
- **Kurum erişimi:** Aboneliğe bağlı makaleler için kampüs ağında olmanız ya da kütüphane erişiminizin tarayıcıda açık olması gerekir.
- **Dosya ve web erişimi:** Ajan bilgisayarınızdaki klasöre dosya yazabilmeli ve web'de arama yapabilmelidir.

## Kullanım

Teşvik klasörünüzde (varsa önceki yılların dosyalarıyla) şunu yazın:

> 2026 faaliyetlerim için akademik teşvik dosyamı hazırla. Google Scholar profilim: …

Diğer örnekler:
- "Teşvik için atıflarımı tara, 30 puana ne kadar kaldığını söyle."
- "Hazırladığım teşvik dosyasını denetle."

## İçerik

| Dosya | İçerik |
|---|---|
| `akademik-tesvik/SKILL.md` | İş akışı ve değişmez kurallar |
| `references/kurallar.md` | Kapsam, puan tablosu, katsayılar; her kuralın dayanağı |
| `references/atif-tarama.md` | Tarama, doğrulama, mükerrer kontrolü, indeks belirleme |
| `references/kanit-belgeleri.md` | Klasör düzeni, kanıt PDF'leri, tablolar |
| `references/denetim.md` | Teslim öncesi kontrol listesi |
| `references/puan-tablosu.csv`, `katsayilar.csv` | Bütün oranlar ve katsayılar, alan gruplarına göre |
| `references/yonetmelik-birlestirilmis-metin.pdf` | Yönetmeliğin birleştirilmiş metni (mevzuat.gov.tr, 21.10.2025 tarihli PDF) |
| `assets/` | Boş atıf tablosu ve kontrol listesi |
| `ornek/` | Doldurulmuş örnek tablo ve kontrol listesi; bütün eserler kurgusaldır |

## Gizlilik
Bu depoya kendi YÖKSİS çıktınızı, imzalı belgelerinizi ya da makale PDF'lerini eklemeyin. Kullandığınız yapay zekâ hizmetinin, yüklediğiniz dosyaları nasıl işlediğini kontrol edin.

## Katkı
Yönetmelik değişikliği ya da üniversitenizin farklı bir uygulaması varsa kaynak bağlantısıyla bildirin.

## Lisans
[MIT](LICENSE). `yonetmelik-birlestirilmis-metin.pdf` resmî mevzuat metnidir ve bu lisansın kapsamında değildir.
