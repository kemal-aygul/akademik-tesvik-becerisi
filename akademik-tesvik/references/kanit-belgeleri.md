# Klasör düzeni, kanıtlar ve tablolar

Aşağıdaki düzen, denenmiş bir örnektir. Üniversiten başka bir biçim istiyorsa ona uy.

## Klasör

```
Akademik Teşvik 2027/            (2026 faaliyetleri)
├── tablo.xlsx                   atıf tablosu
├── kontrol_listesi.xlsx         iç çalışma dosyası, sunulmaz
├── yoksis_cikti.pdf             başvuru sahibi ekler
├── yoksis_imzali.pdf            başvuru sahibi ekler
├── Yayın/
│   └── 1/  Yayin_1.pdf, indeks.pdf
├── Atıf/
│   ├── <Eser>/                  atıf alan eser için kısa ad
│   │   ├── <Eser>_0.pdf         atıf ALAN eserin kanıtı
│   │   ├── <Eser>_1.pdf …       atıf YAPAN eserlerin kanıtları (kopya)
│   │   ├── <Eser>_tablo.pdf     bu eserin tablo sayfası
│   │   └── 1/  <Eser>_1.pdf, indeks.pdf, tam_metin.pdf
│   └── Yedek/                   beyan edilmeyen, belgesi hazır atıflar
└── Bildiri/, Proje/, Araştırma/ … (varsa)
```

Numara üç yerde aynı olmalı: klasör, dosya adı, tablo satırı. Atıf çıkarılırsa numaraları yeniden sırala ve üçünü birlikte güncelle.

## Atıf hangi yolla kanıtlanabilir
Yönetmelik atıf için belirli bir belge saymaz; "örnek, kanıt ve belgelerin ilan edilen usule uygun" sunulmasını ister (m. 6/1). Tereddütte komisyon karar verir (m. 4/4, 5/3). Belge seçerken sıra şudur:
1. Üniversitenin bu yılki rehberi ve duyurusu
2. Üniversitenin önceki sonuç listelerindeki ret gerekçeleri
3. Başvuru sahibinin önceki yıllarda puanı düşülmeden kabul edilen kanıtları. Mümkün olan her kalemde aynı belge türünü ve sayfa düzenini kullan. Geçmiş kabul yalnız örneği bulunan türler için dayanaktır: önceki yıllarda kitap atfı ya da WoS dışı dergi yoksa bunları ayrı grup olarak raporla. Kabul edilmiş olması beyanın doğru olduğunu da göstermez; mükerrer kontrolünü yine yap.
4. Aşağıdaki varsayılan düzen

| Yol | Ne sunulur | Nerede geçerli |
|---|---|---|
| **A. Tam sayfa seti** (varsayılan) | Atıf alan eserin ilk sayfası; atıf yapan eserin ilk sayfası, atıf sayfası, kaynakça sayfası; indeks belgesi | En kapsamlı yol; her kategoride kullanılabilir. Kitaplarda kapak, künye ve yayınevi belgesi eklenir |
| **B. WoS atıf listesi çıktısı** | WoS'ta eserin süzülmüş atıf listesi; bazı yerlerde ek olarak eserin ilk sayfası ve indeks belgesi | Yalnız WoS'ta görünen atıflar ve yalnız bunu kabul eden üniversiteler |
| **C. Yayıncının kendi sayfasının ekran görüntüsü** | Künye, kaynakça ya da kitap bilgisini gösteren sayfa; açık adres ve erişim tarihi | Bazı rehberlerde, gerekli bilgi sayfadan görülebiliyorsa. Metin içi atfı çoğu zaman göstermez |

**Scopus kayıtlarını kanıt olarak kullanma.** Atıf ve indeks belgesi WoS'tan ya da yayıncının (derginin) kendi sayfasından alınır. Bu, Yönetmelikte yazan bir yasak değil, bu becerinin temkinli uygulama kuralıdır; bazı üniversiteler Scopus'u "Diğer" dergiler için dizin olarak kabul eder. Rehber açıkça kabul ediyorsa ek belge olarak konabilir. Dergi sayfasının ekran görüntüsünde Scopus adının geçmesi sorun değildir; işareti diğer bilgilere koy.

Google Scholar, Crossref ve benzeri listeler taramada işe yarar; incelenen rehberlerde tek başına yeterli kanıt olarak geçmiyor.

### Üniversitelere göre (30.12.2026'da incelendi)
| Üniversite | SCI grubu atıflar için WoS listesi |
|---|---|
| Yozgat Bozok, Galatasaray | Asıl belge olarak isteniyor. Bozok, WoS'ta henüz görünmeyen atıf için basım yılı ve indeks belgesini kabul ediyor |
| Muğla (2023) | Atıfa dair belge olarak kabul; kitap atıflarında da |
| Çanakkale Onsekiz Mart | Kabul; liste yoksa tam sayfa seti. ESCI hariç |
| Gebze Teknik, Ardahan | Kabul; eserin ilk sayfasıyla birlikte. Yetersizse tam sayfa seti |
| Kırıkkale İİBF (2023), Uludağ (2020) | Kabul; derginin indeks belgesiyle birlikte |
| Isparta Uygulamalı Bilimler, Akdeniz | WoS çıktısı hazırlama kılavuzu yayımlanmış |
| Osmaniye Korkut Ata | SSS belgesi çelişkili: bir yanıtta yeterli, diğerinde tam sayfa seti de zorunlu |
| Ordu | Liste yerine sayfa seti: iki eserin ilk sayfası, işaretli kaynakça, Master Journal List çıktısı |
| İskenderun Teknik | **Tam sayfa seti zorunlu** (aşağıya bak) |

**İskenderun Teknik Üniversitesi:** Yayımlanmış ayrı bir başvuru rehberi bulunamadı. Ancak 22.01.2026 tarihli ön değerlendirme listesinde Komisyon, birçok başvuruda şu gerekçeyle puan düşmüştür: atıf yapılan eserin ilk sayfası, atıf veren eserin indeks belgesi, atıf veren eserin ilk sayfası, **metin içi atıf kısmı** ve **kaynakça bölümü** "başvuru dosyasında yer verilmesi zorunludur". Aynı listede erken erişim atıfları, SCI diye beyan edilen ESCI atıfları, başka yayına ait kanıt dosyaları ve metinde bulunamayan atıflar da reddedilmiştir.

### WoS çıktısı nasıl alınır (B yolu)
1. WoS Core Collection'da eseri bul, atıf sayısına tıkla.
2. "Publication Years" süzgecinde **"Show final publication year"** seçeneğini aç, faaliyet yılını seç.
3. **Early Access** kayıtlarını dışla.
4. İndeks süzgecinde SCI-Expanded, SSCI ve AHCI'yi seç; **ESCI'yi ayrı** listele.
5. Belge türünde bildirileri, listede başvuru sahibinin kendi yayınlarını çıkar.
6. Listeyi PDF olarak kaydet: web adresi, tarih, eser adı ve süzgeçler görünmeli. Ayrıca "Export → Printable HTML" ile indeks ve yıl bilgisini içeren tam kaydı al.
7. Her eser için ayrı çıktı hazırla ve sayıyı tabloyla karşılaştır.

Süzülmemiş liste kanıt sayılmayabilir. Üniversitenin B yolunu kabul ettiği yazılı olarak görülmedikçe A yolunu hazırla; WoS listesi varsa onu **ek belge** olarak koy.

### İstenen belge bulunamıyorsa
Bütün kalemler için geçerlidir. Önce belgeyi yasal yoldan edinmeyi dene: açık erişim sürümü, kurum erişimi, kütüphaneler arası ödünç, yazardan istek. Olmazsa eldeki **en sağlam** kanıtı sun ve eksiği gizleme.

Tam metni olmayan atıf için tercih sırası:
1. **WoS:** eserin atıf listesi, atıf yapan yayının kaydı ve kaynakçasında eserin göründüğü sayfa
2. **Yayıncının kendi sayfası:** künye ve kaynakça; varsa ücretsiz önizlemedeki ilk sayfalar ve künye sayfası
3. **Yayıncının Crossref'e bildirdiği kaynakça:** yalnız ilk ikisi kaynakçayı göstermiyorsa; neden kullanıldığını notta yaz

PDF'in **ilk sayfasına kısa bir "Açıklama notu"** koy:
- atıf yapan ve atıf alan eserin künyesi
- eksik belge ve nedeni, örneğin "Atıf yapan eserin tam metnine erişim sağlanamadı"
- üç sütunlu tablo: istenen belge, bu dosyada sunulan, sayfa numarası. Sunulamayan belgeye "sunulamadı" yaz.

Notta yalnız doğru ve doğrulanmış bilgi yer alır. Sayfa numaralarını bitmiş PDF'ten kontrol et. Kaynaklar kaynakçayı farklı numaralıyorsa bunu da belirt.

Not, belgenin yerini tutmaz. Metin içi atıf sayfasını zorunlu tutan üniversitede bu atıf reddedilebilir: puanını raporda ayrı göster, yedek atıf ara. Tam metin sonradan bulunursa kanıtı normal düzende yeniden hazırla.

## Atıf kanıt PDF'i (`<Eser>_n.pdf`)
Tek PDF, bu sırayla:
1. **Atıf yapan eserin ilk sayfası**: başlık, yazarlar, dergi, cilt, sayfa ve yıl. Künye satırını işaretle.
2. **Atfın metinde geçtiği sayfa**: atıf cümlesini işaretle. Atıf bir tablodaysa eserin bulunduğu satırın tamamını işaretle.
3. **Kaynakça sayfası**: eserin kaydını işaretle. Kayıt iki sayfaya bölünüyorsa ikisini de koy.
4. **İndeks belgesi**: dergi adı, ISSN ve indeksin göründüğü sayfa. Kitapta bunun yerine künye ve yayınevi belgesi konur.

Eksik belge varsa bunların önüne açıklama notu gelir (yukarıya bak).

İşaretleme sarı ve metni okunur bırakacak biçimde olmalı. Her PDF'i sayfa görüntüsüne çevirip **gözle kontrol et**; numaralı kaynakçada işaretlenen numaranın gerçekten bu esere ait olduğunu doğrula.

`<Eser>_0.pdf`: atıf alan eserin ilk sayfası (başvuru sahibinin adı işaretli) ve derginin indeks belgesi. Kitap bölümüyse kitabın künyesi.

## İndeks belgesi
| Kategori | Belge |
|---|---|
| SCI grubu | Master Journal List'te derginin **profil sayfası** (aşağıya bak) |
| Alan | Derginin alan endeksindeki kaydı |
| Diğer, ESCI'de | Master Journal List profil sayfası; indeks satırında ESCI görünür |
| Diğer, WoS'ta yok | Derginin kendi sayfaları (aşağıya bak) |
| Ulakbim | TR Dizin dergi sayfası: ad, ISSN ve dizinlendiği yıllar |
| Kitap | Dergi indeksi istenmez. Kapak, ISBN ve basım yılını gösteren künye sayfası; yayınevinin uluslararası niteliğini gösteren kendi sayfası (kuruluş ya da faaliyet süresi, aynı alandaki kitap listesi) |

**Master Journal List profil sayfası:** Dergiyi ISSN ile ara, "View profile page" ile aç. Dergi adı, ISSN ve "Web of Science Coverage" tablosu görünmeli; dergi adını ve indeks satırını işaretle. Sayfa ücretsiz üyelikle giriş ister; girişi başvuru sahibi yapar. Giriş yapılamıyorsa aynı bilgileri gösteren arama sonucu sayfası kullanılabilir.

**WoS'ta olmayan "Diğer" dergi:** Yönetmelik m. 7/4 koşullarının her birini derginin kendi sitesinden göster:
- en az beş yıldır, yılda en az bir sayı: arşiv sayfası
- uluslararası editör ya da yayın kurulu: kurul sayfası, ülkeler görünür
- hakemlik sürecinin açıklaması
- makale künyelerine siteden erişim: ilgili sayının sayfası

Varsa derginin kendi sitesinde yazan diğer uluslararası dizinleri de ekle; bazı üniversiteler ayrıca dizin ister. Hangi koşulun hangi sayfada olduğunu kısa notla belirt. Gösterilemeyen koşulu "sunulamadı" diye yaz ve atfı riskli say.

Web sayfası çıktılarında açık adres ve erişim tarihi görünmeli.

## Yayın kanıtı
- **Makale:** yayıncı PDF'i (cilt, sayı ve sayfa bilgisi işlenmiş son hâli) ve derginin Master Journal List profil sayfası. Başvuru sahibinin adını ve künyeyi işaretle. Yönetmelikte ayrı bir Q belgesi isteyen hüküm yoktur; önceki dosyaları bu iki belgeyle kabul edilen başvuru sahibinden Q belgesi istemek zorunlu değildir. Buna karşın birçok üniversite rehberi çeyrekliği gösteren belge ister; İskenderun Teknik'in Ocak 2026 listesinde de "Dergi Q değer belgelenmemiştir" gerekçesiyle düşülen puanlar vardır. Riski başvuru sahibine bildir, kararı ona bırak. Erişim varsa **Q değerini gösteren WoS/JCR sayfasını eklemek** daha güvenlidir. Her durumda hesaptaki Q değerinin YÖKSİS'teki değerle aynı olduğunu kontrol et.
- **Kitap, bölüm, kitap editörlüğü:** yayınevi sözleşmesi ya da davet mektubu gibi belge (Yönetmelik m. 7/4), kapak, künye ve ISBN, yazarlığı gösteren sayfa, yayınevi belgesi.
- **Dergi editörlüğü:** görevi, yılı ve sayıyı gösteren belge; indeks belgesi.

## Kaynaklar (atıf kanıtı)
- [Yozgat Bozok](https://bozok.edu.tr/Dosya/193fbbfd-0.pdf), [Galatasaray](https://dosya2.gsu.edu.tr/page/2025/12/23/akademik-tesvik-odenegi-uygulama-usul-ve-esaslar-2025-103.pdf), [Muğla](https://muweb.mu.edu.tr/Newfiles/1439/dokuman/ek1_-akademik-tesvik-basvuru-rehberi_v3_0_pdf.pdf), [Çanakkale](https://destek.comu.edu.tr/uploads/media/rehber2026.pdf)
- [Gebze Teknik](https://www.gtu.edu.tr/fileman/Files/UserFiles/basin_ve_halkla_iliskiler/duyurular/2025/Akademik%20Te%C5%9Fvik%20Y%C3%B6netim%20Ba%C5%9Fvuru%20K%C4%B1lavuzu.pdf), [Ardahan](https://www.ardahan.edu.tr/Images/Uploads/duyuruyeni/2025/aral%C4%B1k/30/tesvik/ARU%20Akademik%20Te%C5%9Fvik%20K%C4%B1lavuzu%202025.pdf), [Isparta Uygulamalı Bilimler](https://isparta.edu.tr/akademiktesfikdokuman/2025_Akademik_tesvik_kanitlayici_belgeler.pdf)
- [Osmaniye SSS](https://www.osmaniye.edu.tr/uploads/ana-sayfa/SSS.pdf), [Ordu](https://akademiktesvik.odu.edu.tr/files/other/2025_tevik_Bavuru_Klavuzu.pdf), [Uludağ 2020](https://uludag.edu.tr/dosyalar/akademiktesvik/2020/akademik_tesvik_dikkat_edilecek_hususlar_2020.pdf)
- [İskenderun Teknik duyurusu, 22.01.2026](https://iste.edu.tr/duyuru-merkezi/2026/01/22/6346)

## Diğer faaliyetler
| Tür | Belgeler |
|---|---|
| Proje | Destekleyen kurumdan rolü, süreyi ve sonuçlandığını gösteren yazı |
| Araştırma | Yönetim kurulu izni, başarılı bulunan sonuç raporu ve onayı, süreyi gösteren belge |
| Tebliğ | Bildiri kitabının kapağı, ISBN ve içindekiler sayfası, bildirinin tam metni, sözlü sunumu gösteren program sayfası, katılım belgesi, ülke ve katılımcı dağılımı, üniversite yönetim kurulu kararı. Kararda en az beş yabancı ülke ve yarıdan fazla yurt dışı tebliğ koşullarının yazılı olduğunu kontrol et |
| Patent | İncelemeli tescil belgesi; yabancı dildeyse gerekirse onaylı çeviri |
| Tasarım | Sözleşme, uygulandığını ya da ticarileştiğini gösteren belge |
| Sergi | Tarih, yer, bireysel ya da karma niteliği, uluslararası ise kurul onayı |
| Ödül | Ödül belgesi, en az beş kez verildiğini ve jürisini gösteren sayfa |

## `tablo.xlsx`
Şablon: `assets/tablo-sablon.xlsx`.
- **Tablo** sayfası: her satırda atıf alan bir eser, sütunlarda kategori sayıları, altta toplam.
- **Her eser için bir sayfa**: her satırda atıf yapan bir eser; ait olduğu **tek** sütunda `X`. "Eser1" sayfasını kopyalayıp adını değiştir, "Tablo" sayfasındaki formülleri yeni sayfaya bağla.
- Biçim: Calibri 11, ince kenarlık, ortalı `X`; başka renk ya da not yok. Önceki yılların tablosu varsa onun biçimini aynen kullan.
- Eser sayfasını tek sayfalık `<Eser>_tablo.pdf` olarak dışa aktar.
- "Tablo" sayfasındaki sayılar YÖKSİS'e girilecek sayılardır.

## `kontrol_listesi.xlsx`
Şablon: `assets/kontrol-listesi-sablon.xlsx`. "Ayarlar" sayfasında alan grubunu (A1–A4) seç; puanlar buna göre hesaplanır. "Yayınlar" sayfası yalnız SCI grubu araştırma makalelerini hesaplar; diğer türleri `kurallar.md` tablosuna göre hesapla.
