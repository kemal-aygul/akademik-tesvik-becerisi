---
name: akademik-tesvik
description: Türkiye'deki devlet üniversitelerinde akademik teşvik ödeneği başvuru dosyasını hazırlar ve denetler - önceki yılın yayın ve atıflarını tarar, puanı hesaplar, atıf kanıt PDF'lerini, tabloları ve kontrol listesini üretir. Tetikleyiciler - "akademik teşvik", "teşvik dosyası hazırla", "teşvik puanı hesapla", "atıflarımı tara", "teşvik atıf tablosu", "YÖKSİS teşvik başvurusu", "teşvik dosyamı denetle".
---

# Akademik teşvik dosyası

Amaç: Komisyonun her beyanı tek bakışta doğrulayabileceği, mükerrer ya da belgesiz beyan içermeyen bir başvuru klasörü.

"Teşvik N" başvurusu, **N−1 takvim yılının** (1 Ocak – 31 Aralık) faaliyetlerini kapsar. Örnek: 2027 başvurusu = 2026 faaliyetleri.

## Değişmez kurallar

1. **Uydurma yok.** Yayın, atıf, cilt, sayfa, indeks, Q değeri veya DOI tahmin edilmez. Doğrulanamayan bilgi "doğrulanamadı" diye yazılır.
2. **Görmediğin atfı "hazır" sayma.** Eserin hem metin içinde hem kaynakçada geçtiğini tam metinden gör. Göremiyorsan durumu "tam metin eksik"tir; eldeki en sağlam belgelerle açıklama notlu kanıt hazırlansa bile puanını ayrı göster.
3. **Cilt ve sayfa (ya da makale) numarası almamış yayın beyan edilmez.** Erken erişim, "in press" ve "online first" yayınlar "Bekleyenler" sayfasına gider.
4. **Bir atıf bir kez beyan edilir.** Önceki yılların tablolarıyla karşılaştırmadan tablo tamamlanmış sayılmaz.
5. **Resmî işlemler kişiye aittir.** YÖKSİS'e giriş, beyan, imza ve gönderim başvuru sahibinindir. Parola isteme, robot doğrulamasını (CAPTCHA) geçmeye çalışma.
6. **Nihai karar komisyonundur.** Yoruma açık durumu puana sessizce katma; ayrı göster ve başvuru sahibine sor.
7. **Önceki yılların klasörlerini değiştirme**, yalnızca oku.

Yanlış beyanın sonucu ağırdır: Kapsama girmediği sonradan anlaşılan faaliyetlerin ödemesi yasal faiziyle geri alınır (Yönetmelik m. 10/5).

## Hangi dosyayı ne zaman oku

| Dosya | Ne zaman |
|---|---|
| [references/kurallar.md](references/kurallar.md) | Neyin sayılacağına karar verirken ve puan hesaplarken |
| [references/atif-tarama.md](references/atif-tarama.md) | Atıf ararken, sınıflandırırken, tam metin indirirken |
| [references/kanit-belgeleri.md](references/kanit-belgeleri.md) | Klasör kurarken, kanıt PDF'i ve tablo hazırlarken |
| [references/denetim.md](references/denetim.md) | Teslimden önce ya da hazır bir dosyayı denetlerken |
| [references/puan-tablosu.csv](references/puan-tablosu.csv), [references/katsayilar.csv](references/katsayilar.csv) | Puanı betikle ya da tabloyla hesaplarken |
| [references/yonetmelik-birlestirilmis-metin.pdf](references/yonetmelik-birlestirilmis-metin.pdf) | Kuralın özgün metni gerektiğinde ya da tereddütte |
| `ornek/` | Doldurulmuş tablonun nasıl göründüğünü görmek için; içerik tamamen kurgusaldır, başvuruya kopyalama |
| `assets/tablo-sablon.xlsx` | Komisyona sunulacak atıf tablosu |
| `assets/kontrol-listesi-sablon.xlsx` | Başvuru sahibinin iç çalışma dosyası, komisyona sunulmaz |

## İş akışı

### 1. Bilgileri topla
Önce klasördeki dosyaları (önceki yılların tabloları, YÖKSİS çıktıları, özgeçmiş) oku. Yalnız oradan çıkmayanları, tek seferde sor:

- Ad soyad ve yayınlardaki yazım biçimleri (Türkçe karakterli/karaktersiz, evlilik öncesi soyadı, kısaltma)
- Üniversite, birim, kadro unvanı ve temel alan (puan sütununu belirler: A1–A4)
- Eser listesi ya da Google Scholar, ORCID, Scopus, WoS profili
- Önceki yılların teşvik tabloları; ilk başvuruysa bunu not et
- O yıl biten proje, araştırma, patent, tasarım, sergi, tebliğ, ödül, editörlük
- Devlet üniversitesi kadrosuna geçiş tarihi ve öncesinde üretilen eserler
- Üniversitenin bu yılki takvimi, rehberi ve istediği dosya biçimi; atıf kanıtı olarak WoS listesini mi, tam sayfa setini mi istediği
- Önceki yıllarda sunulan kanıtlardan puanı düşülen oldu mu, hangi gerekçeyle
- Tam metinleri indirebilmek için ChatGPT ya da Claude'un Chrome eklentisi kurulu ve bağlı mı, kurum erişimi (kampüs ağı) var mı

### 2. Güncel kuralları doğrula
`kurallar.md` içindeki doğrulama tarihine bak. Yönetmelikte sonradan değişiklik olup olmadığını mevzuat.gov.tr ve Resmî Gazete'den, takvimi ve ek belge isteklerini üniversitenin kendi sayfasından kontrol et. Üniversitenin duyurusu bu becerideki uygulama önerilerinden önce gelir.

### 3. Klasörü kur
Önceki yılların düzeni varsa onu aynen sürdür. Yoksa `kanit-belgeleri.md` içindeki düzeni kullan ve şablonları kopyala.

### 4. Yayınları ve diğer faaliyetleri işle
Her yayın için künye, yazar sayısı, k, indeks ve Q değerini bul; belgesini klasöre koy. Atıf dışındaki faaliyet türlerini atlama; bilgi yoksa sor.

### 5. Atıfları tara ve sınıflandır
Kapsamdaki **her eser için ayrı** tarama yap. Sonuçları üçe ayır: tabloya girenler, bekleyenler, elenenler (gerekçesiyle).

### 6. Kanıtları hazırla
Önceki yılların dosyası puan düşülmeden kabul edildiyse kanıtlarının içini (sayfa sırası, işaretler, indeks sayfasının türü) incele ve aynı biçimi kullan; bu yılki rehber başka bir şey istiyorsa rehbere uy. Örnek yoksa varsayılan yol, tabloya giren her atıf için işaretli kanıt PDF'i, indeks belgesi ve tam metindir. WoS atıf listesiyle yetinmek ancak üniversitenin rehberi bunu açıkça kabul ediyorsa mümkündür (`kanit-belgeleri.md`, "Atıf hangi yolla kanıtlanabilir").

İstenen bir belge bulunamıyorsa eldeki en sağlam kanıtı sun ve PDF'in başına nedenini anlatan kısa bir açıklama notu koy (`kanit-belgeleri.md`, "İstenen belge bulunamıyorsa"). Scopus'u taramada kullan, kanıt olarak sunma.

### 7. Tabloları doldur, puanı hesapla
Ham puanı, 30 üst sınırı uygulanmış net puanı ve toplamı ayrı göster. Toplam 30'un altındaysa ödeme yapılmaz; bunu açıkça söyle.

Atıf puanı 30'a ulaştığında, reddedilebilecek atıflara karşı birkaç yedek atfın belgelerini `Atıf/Yedek` klasöründe hazır tut.

### 8. Denetle ve raporla
`denetim.md` listesini uygula. Raporda şunları ver: puan özeti, eksik belgeler, başvuru sahibinin karar vereceği konular, kendisinin yapacağı işler ve son tarih. Belgesi eksik ya da açıklama notlu kanıta dayanan puanı ayrı belirt ve bunlar reddedilirse toplamın kaç olacağını yaz.

## Gizlilik ve telif
- YÖKSİS çıktısı telefon, adres ve imza içerir; dış servislere yükleme.
- Dış aramalarda DOI ve eser başlığı kullan; kişisel iletişim bilgisi gönderme.
- Tam metinler yalnız başvuru sahibinin yasal erişimiyle alınır ve herkese açık yerde paylaşılmaz.
