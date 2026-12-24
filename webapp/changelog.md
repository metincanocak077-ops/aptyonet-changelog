# Apt Yönet'e Neler Eklendi

Apt Yönet apartman ve site yönetim programına eklenen yenilikler ve yapılan iyileştirmeler. En yeni sürüm en üsttedir.

## v1.7 — 22–24 Aralık 2026

Hesaplar, Daireler, Aidatlar ve Giderler listeleri yeni görünüme kavuştu; satıra tıklayınca açılan yan pencereyle kişinin bakiyesi ve açık borçları tek bakışta görülüyor. Tahsilat pencereleri sadeleşti, banka ekstresi eşleştirmede banka masrafı gönderene yansıtılabiliyor. Teklif bütçesi, tedarikçi mutabakatı, çok dilli SMS ve sayfa yenilemeden tema değişimi eklendi.

#### Hesaplar ve Daireler
- Hesaplar ve Daireler listeleri yeni görünümde: sayılı hazır kutular (borçlu, vadesi geçen, alacaklı, kiracılı, boş…), süzgeç paneli ve etiketler; sayfa yenilense de süzgeçler hatırlanır.
- Satıra tıklayınca yan pencere açılır: bakiye, açık borçlar, iletişim, Tahsilat / WhatsApp düğmeleri; ok tuşlarıyla önceki/sonraki kişiye geçilir.
- Gecikme faizi ayrı sütunda; "Gecikme faizi olanlar" süzgeci eklendi. Bakiyenin üzerine gelince borcun yaşı görünür.
- Daire numaraları tüm sistemde 01–09 biçiminde.
- Daire detay sayfası yenilendi: kat maliki ve kiracı kutuları, daire bilgileri, eski sakinler tablosu ve notlar. Eski sakini geri getirme düğmesi belirgin hale geldi.
- Daire Toplu Güncelle blok seçerek çalışır; daire tipi ve kat toplu değiştirilebilir (hesabı olmayan dairelerde de). Tip, kat ve eksik bilgiye göre süzgeç, daire no araması (40-60 gibi aralıkla) ve seçilenlere toplu yazma çubuğu var.
- Sakin, tedarikçi ve personel ekle/düzenle pencereleri yeni görünümde. Şehir ve ilçe listeden seçilir (81 il, 973 ilçe).

#### Tedarikçiler
- Tedarikçiye e-posta, vergi dairesi/no, hizmet alanı, varsayılan gider kategorisi ve ödeme vadesi eklenebilir; Gider Ekle bu bilgileri kendiliğinden doldurur.
- Tedarikçi çalışanları (ad, görev, telefon, e-posta, yetkili kişi) kaydedilebilir.
- Cari hesap mutabakatı: mutabakat mektubu PDF'i ve ekstre eki, imzalı dosya yükleme, mutabık / değil sonucu.

#### Aidatlar, Giderler ve Tahsilat
- Aidatlar ve Giderler sayfaları yeni görünümde: özet kartları, sayılı durum sekmeleri, sayfa içi süzgeç paneli, satıra tıklayınca detay.
- Tüm tahsilat pencerelerinde sakinin açık borçları listelenir; otomatik (eskiden yeniye) ya da elle seçilerek düşülür, gecikme sıfırlanabilir veya değiştirilebilir.
- Ödeme şekli kasadan kendiliğinden gelir (banka → Havale, kasa → Nakit); ayrıca seçmek gerekmez.
- "Banka kesintisi var" seçeneği: gönderilen ile hesaba geçen arasındaki fark tahsilatta not edilir.
- Hesap detayındaki Tahsilatlar görünümünde Kasa/Banka sütunu, yıl ara toplamları, kapattığı borçlar ve tek tıkla makbuz oluşturma var.
- Makbuz dili gerçek bayraklı tek pencereden seçilir; numarası olmayan tahsilatta önce makbuz numarası önerilir.

#### Banka ekstresi eşleştirme
- Yurtdışından gelen havalenin banka masrafı gönderene yansıtılabilir: masraf bankaya "Banka Masrafı" olarak düşer, aynı tutar kişiye faizsiz borç yazılır ve gelen para önce bu borcu kapatır, kalanı mevcut borçlara gider. Masraf iki kez düşmez.
- Tahsilat penceresinde kat maliki / kiracı seçimi standart hesap aramasıyla yapılır: daire ve isim birlikte görünür, "a2", isim, telefon ya da hesap numarasıyla aranır.
- Banka açıklamasındaki fazla boşluklar temizlenerek yazılır.

#### Kasa ve Banka
- Kasa detayında hareket süzgeci açılır panel oldu: anında güncelleme, arama, hazır dönemler, kaldırılabilir etiketler.
- Kasa ekstresinde her tür seçeneği yalnız kendi türünü gösterir; Banka Masrafları, Diğer Gelirler ve Devir seçenekleri eklendi.
- Özel kasa sayfasında Yazdır, PDF ve Excel.
- Kasa transfer detayı yeni görünümde.

#### Bütçe
- Aynı yıl için birden fazla bütçe hazırlanabilir.
- Teklif bütçesi: başka bir siteye teklif vermek için emsal sitenin giderlerinden veya bütçesinden, daire sayısına oranlanmış bütçe ve daire başı aylık aidat. Sakinlere görünmez.

#### SMS, e-posta ve bildirimler
- SMS sistem şablonları 7 dilde; her kişiye kendi dilinde gider. "Geciken Borç Uyarısı" şablonu eklendi.
- NetGSM API anahtarı girilirse Rusça, Arapça ve emojili SMS'ler doğru harflerle gider.
- Bildirim kayıtları ve gönderim geçmişi yeni görünümde: durum kutuları, kanal düğmeleri, arama, hata sebebi satırda.
- SMS başlığında nokta, tire ve & kullanılabilir; SMS'e HTML kalıntısı gitmez.
- Yeni {login} alanı giriş sayfasının adresini verir.

#### Görünüm ve kullanım
- Yeni Görünüm paneli: mod, tema, menü ve genişlik sayfa yenilenmeden değişir; Arapçada sağdan sola.
- Açık/koyu tema tek tıkla, sayfa yenilenmeden değişir.
- Telefonda pencereler tam ekran açılır, boşluğa tıklayınca kapanmaz; özet kartları alt alta.
- Raporlar sayfasında son açılan 3 rapor üstte.
- Sistem Günlüğü yeni görünümde; alt yönetici ve denetçi işlemleri kişi adıyla görünür.
- Aile üyelerinde kan grubu ve yakınlık listeden seçilir.

#### Üyelik
- Üyelik iptali panelden yapılabilir: telefona onay kodu ve şifre ile; iptal öncesi devir dosyası indirme önerilir.

#### Düzeltmeler
- Site sıfırlandıktan sonra ana sayfadaki Kasa ve Bankalarım ve Tahsilat Durumu kutuları eski rakamları göstermiyor.
- Site sıfırlamada süper admin kullanıcı hesabına geçmişken sitenin sahibinin şifresi istenmiyor; yalnız kendi doğrulama kodu soruluyor.
- Bildirimden başka siteye geçince üst çubukta eski sitenin adı kalmıyor.
- Gecikmesi düşen ve kalanı sıfırlanan borç kapanır; vadesi gelmemiş borçta eski gecikme sıfırlanır.
- Üyelik sayfasında TL tutarlar site para birimiyle görünüyordu, düzeltildi.
- Uzun raporların PDF ve yazdır çıktısı artık hata vermiyor.
- Kasa detayında arama kutusu çalışıyor.
- Aynı tarayıcıda birden fazla hesap "30 gün hatırla" ile hatırlanabiliyor.
- Silinmiş kategoriler aidat ve gider listelerinde çıkmıyor.

#### Güvenlik
- Yüklenen dosyaların türü içeriğinden kontrol edilir; yükleme klasöründe kod çalıştırılamaz.
- Not alanı en fazla 500 karakter.

---

## v1.6 — 20–21 Aralık 2026

Banka ekstresi eşleştirme daha esnek hale geldi, Yönetim Özeti 12 aylık tabloyla ve yeni PDF çıktısıyla genişledi, Toplu İşlemler yeni süzgeçlere kavuştu. Sayaçlar, Bütçe, Telefon Rehberi, Destek Talepleri ve Puantaj ekranları yeni görünüme taşındı.

#### Banka ekstresi eşleştirme
- Site para biriminden farklı bir bankadan (örneğin Euro sitede TL hesap) gelen ödeme, güncel kurla dövizli tahsilat olarak eklenebilir; kur veya borçtan düşecek tutar elle de yazılabilir.
- Tahsilat eklerken "Hangi borçlara düşsün?" seçeneği: sakinin açık borçları listelenir; otomatik (eskiden yeniye) ya da borçlar elle seçilerek düşülür, gecikme sıfırlanabilir veya değiştirilebilir.
- Cari hesaba ait olmayan banka hareketleri (faiz geliri, banka masrafı, para girişi/çıkışı) doğrudan eşleştirme ekranından işlenir; kategori renkli listeden seçilir.
- Açıklamaya "Banka:" öneki eklenmez, bankadan gelen açıklama aynen yazılır.
- Pencereler dışarı tıklayınca kapanmaz, girilen bilgi kaybolmaz.

#### Yönetim Özeti
- Aylık özet açılışta bu ayı gösterir ve geçen ayla karşılaştırır.
- Son 12 ay tablosu: ay ay kesilen aidat, tahsilat, gider, fark ve tahsilat oranı.
- En çok borcu olan sakinler (kaç aydır geciktiği ile) ve dönemin en büyük giderleri.
- PDF ve Yazdır baştan yapıldı: ekrandaki özet kutuları, 12 ay tablosu ve listeler çıktıda da var; hangi bölümlerin çıktıya gireceği seçilebilir.

#### Toplu İşlemler
- Kısmen ödenmiş borçlar da listede, sarı rozetle görünür; bunlar silme, aktarma ve gecikme sabitlemede güvenlik için atlanır.
- Yeni süzgeçler: ödeme durumu, toplam borcu en az, gecikmiş aidat en az, sadece gecikmesi olanlar.
- "Kişi bazında" görünüm: her sakin tek satırda; seçince o kişinin tüm borçları seçilir.
- Süzgeç seçince liste anında gelir, "Filtrele" düğmesine gerek kalmadı; seçili tutar tüm sayfalardaki seçimleri sayar.

#### Sayaçlar
- Rapor sayfası yenilendi: 12 aylık grafik, daire daire tablo, Yazdır ve Excel.
- Sayaç yönetimi sayfalı tabloya geçti; okuması olmayan sayaçlar toplu silinebilir.
- Sayaç değişiminde ayın faturası kesilmişse kapanış okuması sonraki aya yazılır.
- Euro sitelerde fatura ve tarifeler site para biriminde gösterilir.

#### Personel
- Maaş/SGK eklerken aylık ücret ve "{Ay} maaşı" açıklaması kendiliğinden dolar; puantaja göre ödenecek tutar bilgi olarak gösterilir.
- Personel ve tedarikçiye verilen avans, açık alacaklara sonradan mahsup edilebilir.
- İşten ayrılmış personel görev ekranlarında gösterilmez.

#### Yeni görünüm
- Bütçe, Telefon Rehberi, Destek Talepleri ve Puantaj pencereleri yeni görünüme taşındı.
- Destek taleplerinde SMS bildirimi kaldırıldı (yalnız e-posta).

#### Düzeltmeler
- Gün Sonu raporunda bankadan yapılan gider ödemeleri artık Havale sütununda görünür (eskiden Nakit görünüyordu).
- Rapor PDF ve yazdır çıktılarında tablo başlıkları gereksiz yüksek çıkıyordu, düzeltildi.
- Özel Rapor'daki Gelir-Gider tablosu yalnızca Diğer Gelirler modülü açık sitelerde gösterilir.
- Personeller raporu aktif personeli eksiksiz listeler.
- Üç nokta menülerinin bazı sayfalarda açılıp kapanmaması düzeltildi.

---

## v1.5 — 1–19 Aralık 2026

Aralık 2026 sürümü; günlük görevler, puantaj ve yasal bordro, doğum günleri, banka ekstresi eşleştirme, toplu tahsilat ve toplu gider gibi yeni özellikler getiriyor. Sakin paneli baştan yeni bir görünüme kavuştu, bütçe ve raporlar bölümü ise önemli ölçüde genişledi.

#### Günlük görevler
- Personele fotoğraflı iş takibi: görevi departmana veya kişiye atayın; her gün, haftalık, aylık ya da tek seferlik tekrar belirleyin.
- Personel görevi fotoğrafla (en fazla 3) ve notla tamamlar; yönetici tekrar yapılsın diye geri gönderirse personel nedenini görür.
- Personel, görevden bağımsız olarak yöneticiye sorun bildirebilir; yöneticiye ekranda hatırlatma kartı çıkar.
- Görevlerde gün gün takip, personele göre süzme ve fotoğraflı PDF çıktısı var.
- Personelin sayfasında Yapılacak, Yaptıklarım ve Bildirimlerim sekmeleri bulunur.
- Fotoğraf görüntüleyicide ileri-geri gezinebilir, indirebilir ve WhatsApp'ta paylaşabilirsiniz.

#### Puantaj ve bordro
- Net ücret hesabı yapan bordro, çalışma ayarları ve departmanlar eklendi.
- Resmi tatiller ve hafta tatilleri puantajda otomatik görünür.
- Yasal Bordro sekmesi: SGK, işsizlik, gelir vergisi ve damga vergisi hesabı, ücret hesap pusulası PDF'i ve bordro listesi Excel'i.
- Aylık imzalı çizelge, yıllık izin bakiyesi, fazla mesai, devamsızlık ve SGK eksik gün raporları eklendi.
- Yıllık fazla mesai sınırı aşılırsa kayıt yapılır ve uyarı çıkar.
- Kapalı ayın kilidini yalnızca site sahibi açabilir.
- Hücrenin üzerine gelince günün tüm bilgisi tek kutuda görünür.

#### Doğum günleri ve hatırlatmalar
- Yönetim altında Doğum Günleri: yaklaşan liste, WhatsApp'a tek tıkla mesaj ve SMS ile gönderim.
- Her yıl doğum günü sabahı otomatik SMS planlanabilir; kredi yoksa gönderilmez ve yöneticiye uyarı çıkar.
- Mesajlar her dilde hazır gelir, siteye özel de yazılabilir; gönderim geçmişi sayfasından süzülür, CSV olarak indirilir.
- Zamanı gelen hatırlatmalar ekranda kart olarak çıkar; Tamam veya Ertele seçilebilir.
- Notlara tarih ve saat, takvime "tüm gün" seçeneği eklendi.

#### Karar defteri
- Karar defteri yeni görünüme taşındı: durum adımları, oylama kutuları ve tek Kaydet çubuğu.
- Karar iptal edilebilir ve geri alınabilir; tek karar ve defterin tamamı PDF olarak alınabilir.
- Son tarihi yaklaşan kararlar hatırlatma kartında görünür; yayınlanan karar sakinde "Yeni" rozeti taşır.
- Silinen kararlar ayrı sayfada geri yüklenebilir veya kalıcı silinebilir.
- Aynı yıl aynı karar sayısı girilemez.

#### Periyodik bakım
- Bakım listesi ve detay sayfası yenilendi; kart üzerinden "Yapıldı işaretle" ile tek tıkla kayıt yapılır.
- Günü gelen veya geciken bakımlar ekranda tek hatırlatma kartında satır satır görünür.
- Takvimdeki bakımlar kendi sayfasına gider ve duruma göre renklenir.

#### Aidat ve tahsilat
- Toplu Tahsilat: banka dökümü veya elden ödemeler tek ekranda girilir, önce kontrol ekranı gelir, hata varsa hiçbiri kaydedilmez; tümü tek tıkla geri alınabilir.
- Toplu tahsilatta gecikme silinebilir veya azaltılabilir, silinen tutar geri getirilebilir.
- Borca tahsilatta "Gecikmeyi sıfırla" seçeneği eklendi.
- Tahsilatın tarihi sonradan değiştirilebilir.
- Toplu borçlandırma yeni ve daha rahat bir ekrana kavuştu; daire seçimi aranabilir.
- Aidat görevi silerken hangi borçların silineceği listelenir, seçerek silme yapılabilir.
- Tahakkuk tarihi seçilince vade ve tekrar bitişi kendiliğinden dolar; vade için "kaç gün sonra" kutusu eklendi.
- Yeni Aidat artık ayrı sayfa değil, Aidatlar sayfasında açılan bir pencere.
- Açılış bakiyesi borçları otomatik "Açılış Bakiyesi" kategorisi alır.

#### Giderler
- Toplu Gider: ay sonu faturaları tek ekranda girilir, ödendi olanlar aynı anda kasadan düşülür, tümü geri alınabilir.
- Gider listesinde tutar aralığı süzgeci ve vadeye göre yıl/ay süzme eklendi.
- Telefondan gider detayında fotoğraf çekerek veya dosya seçerek hızlı evrak eklenir; büyük resimler otomatik küçültülür.
- Ödenen giderin fatura numarası ödeme açıklamasına yazılır.
- Gider formunda "kaç gün sonra" vade kutusu ve yumuşak tonlu Ödenecek/Ödendi seçimi var.

#### Hesaplar ve daireler
- Excel ile toplu hesap ekleme baştan yazıldı: şablon doğrulama, hatalı satırı ekranda düzeltme, tek tarihle toplu vade yazma, blok blok ilerleme çubuğu.
- Excel ile toplu Personel ve Tedarikçi ekleme eklendi.
- Toplu hesap düzenleme ve toplu ekleme ekranları yenilendi; ülke, dil ve daire tipi toplu uygulanabilir.
- Daire katı hazır listeden seçilir; siteye özel kat tipleri her dilde adlandırılabilir.
- Hesap detay sayfası animasyonlu yeni profil kartına kavuştu; sakinin giriş bilgisi kendi dilinde tek tıkla kopyalanır.
- Hesap listesine Dil ve Ülke süzgeçleri eklendi.
- Açılış bakiyesi, hesapta başka kayıt yokken düzenlenebilir.
- Üstteki arama kutusunda B1-3, B1/3, b1 03 gibi yazımlar da doğru daireyi bulur.
- Gizli kalmasını istediğiniz alanlar (telefon, e-posta vb.) boşken gizlenir.

#### Kasa ve banka
- Banka ekstresi eşleştirme: xls/xlsx/csv yükleyin; sistem tahsilat ve giderlerle otomatik eşleştirir, hesap önerir, tek havaleyi birden çok daireye bölebilirsiniz.
- Ekstrede yalnızca yüklenen dosyaya göre listeleme ve bankayı değiştirme seçenekleri var.
- TL kasadan döviz kasaya döviz alımı (iadesiyle birlikte) eklendi.
- Banka hesabında IBAN zorunlu hale geldi; kartta IBAN ve hesap bilgisi tek tıkla kopyalanır.
- Banka ve kasa devir kayıtları düzenlenebilir veya silinebilir.
- Kasalar ve kasa detay sayfaları yeni görünüme geçti; Yeni Kasa/Banka artık pencerede açılır.
- Dövizli tahsilat, hesap ekranlarında "X ile ödendi" ve kur bilgisiyle görünür.

#### Diğer gelirler
- Aidat dışı peşin gelirler için yeni modül: dövizli kasa, kur veya karşılık yazma, zorunlu kategori.
- Diğer Gelirler Raporu: hizmet takvimi, kişi ve blok özetleri, serbest pivot, Excel/PDF/Yazdır.
- Bilançoda "Diğer gelirler dahil" anahtarı eklendi.

#### Bütçe
- Bütçe kalemleri sitenin kayıtlarından gelir; tutar ve artış yüzdesi elle ayarlanır, değişiklikler kendiliğinden kaydedilir.
- Daire başı aylık tutar, ek aidatla ayrı toplanan işler ve taksitler eklendi.
- Kanuna uygun daire payı, karar bilgisi, tebliğ yazısı (kişinin dilinde) ve yıl sonu denetçi raporu hazırlanır.
- Yıl sonu tahmini: toplanacak, ödenecek, avans ve yıl sonu bakiyesi; döviz sitelerinde güncel kurla hesaplanır.
- PDF çıktısında imza alanı, dikey/yatay seçimi, bayraklı dil menüsü ve Excel aktarımı var.
- Karşılaştırma dönemi seçilebilir; yeni bütçede dönem yıla göre kendiliğinden gelir.

#### Raporlar
- Nakit Akış Raporu: ay/çeyrek/yıl pivotu, gider dağılımı grafiği, PDF/Excel/Yazdır.
- Site Gün Sonu raporu: kasa ve çalışan bazında günün özeti.
- Site Birim Fiyatı raporu ve İşlem Özeti (günlük/haftalık girilen kayıtlar) eklendi.
- Özel Rapor Tasarlayıcı: kendi raporunuzu seçimlerle kurar, kaydeder, çıktı dilini seçersiniz.
- Raporlar sayfasına Harita ve Kart görünümleri geldi.
- Bilanço yeni görünümle açılır; sakinlerden devir alacağı ve borcu ayrı satırda gösterilir.
- Yönetim Özeti yeni görünümle yenilendi: tahsilat oranı halkası, otomatik özet cümleleri, önceki dönem karşılaştırması.
- Tarih seçici tüm raporlarda yenilendi: hazır dönemler ve özel aralık tek yerde.
- Excel çıktıları daha düzenli: başlık, renkli satırlar, sabit başlık satırı; geniş tablolar PDF'te sayfalara bölünür.
- Borç Durumu raporunda ay pivotu sakin, tedarikçi ve personel için ayrı görülebilir.

#### İcra takibi
- İcra listesi, detay, yeni dosya ve avukat sayfaları yeni görünüme taşındı.
- Dosya bilgileri düzenlenebilir; dosya yazdırılabilir veya PDF alınabilir.
- Farklı para birimiyle tahsilat (örneğin Euro sitede TL ödeme) güncel kurla işlenir.
- İcra masrafı isteğe bağlı olarak ödemelere de işlenir.
- Dosya, giriş gerektirmeyen salt okunur bağlantıyla avukata veya başkalarına gönderilebilir; kimin ne zaman açtığı izlenir.
- Tahsilatı, masrafı veya ödemesi olan dosya silinemez.
- Dosya olaylarında e-posta bildirimi (varsayılan kapalı) açılabilir.

#### Şirket paneli
- Yeni Genel Bakış: kurulum rehberi, site kartları, "dikkat isteyenler" listesi, 12 aylık tahsilat-gider grafiği.
- Tüm sitelerde arama, ortak takvim, sözleşme ve belgeler (bitiş uyarılı) ve ekip yönetimi eklendi.
- Siteden ayar kopyalayarak yeni site açılabilir.
- Şirket raporlarında site seçimi (tümü, tek veya birkaç site) ve tek para biriminde toplam var.
- Haftalık özet e-postası gönderilir; önizlenebilir.

#### Sakin paneli
- Sakin paneli baştan yeni tasarımla yenilendi: marka mavisi, karşılama kartı, açık/koyu tema anahtarı.
- Borçlarım, Ekstre, Tahsilatlar, Ödemeler, Cari bakiyeler, Anketler, Duyurular, Kasalar, Bütçe ve Komşular sayfaları yenilendi; tüm sayfalarda ev ikonlu yol çubuğu var.
- Yeni duyuru, anket ve blog yazıları menüde "Yeni" rozetiyle görünür.
- Çok daireli sakin tek girişle diğer dairelerine geçer.
- Hesabım altında Tahsilatlarım ve Notlarım (yönetimin paylaştığı notlar) eklendi.
- Yetkiler: Araçlar, Demirbaşlar, Destek talepleri ve Gider evrakları sakine açılıp kapatılabilir.
- Yönetici "Sakin Gözüyle Gör" ile salt okunur önizleme yapabilir.
- İcradaki borçlar sakinin borç listesinde ayrı grup olarak görünür.
- "Eksik bilgileri zorunlu doldurt" ayarı çalışır hale geldi.

#### Destek talepleri
- Talep ve mesajlara en fazla 3 fotoğraf veya PDF eklenebilir.
- Destek sorumlusu atanır; sorumluya e-posta/SMS bildirimi gider.
- Büyük siteler için sayfalama, sorumlu ve tarih süzgeci, tıklanabilir özet kutuları eklendi.
- Talep arşivi: elle veya otomatik arşive alma, kapalı talebi kalıcı silme.

#### Bildirim, SMS ve e-posta
- Bildirimler sayfası yeni görünümle sadeleşti; gönder ve yönet en üstte.
- SMS paket satın alma sayfası koyu temaya uygun yeni görünüme kavuştu.
- Kullanıcı Giriş raporundan giriş bilgileri e-postayla gönderilebilir.
- E-posta ile şifre sıfırlama tek kullanımlık bağlantıyla yapılır.

#### Yönetim modülleri (anket, duyuru, galeri, takvim, araç)
- Yönetim Masası yeni "büyük cam kart" görünümüne geçti; son girilen modüller ve sayfalar hızlı erişimde.
- Duyuru ve anket ekranları yenilendi; anketlerde daire başına tek oy, e-posta bildirimi ve hatırlatma, sonuç yazdır/PDF eklendi.
- Galeri yenilendi: mozaik albümler, toplu silme/taşıma, albüm geçmişi, yayınla/yayından kaldır.
- Takvim, Araçlar, Demirbaşlar, Doğum Günleri ve Blog ekranları yeni görünüme taşındı.
- Çıkış yapan sakinin araçları listede gizlenebilir.
- Hazirun listesi isimsiz hazırlanabilir.

#### Site ayarları
- Sakin paneli yetkileri gruplu kartlarla yeniden düzenlendi; anahtarlar anında kaydedilir.
- Ek yöneticiye "Sakin Gözüyle Gör" ve "Kullanıcı No · Şifre görme" yetkisi verilebilir.
- Site Verilerini Sıfırla seçime dayalı yapıldı: finans, hesaplar, yönetim ve kayıtlar bölümleri ayrı seçilir (yalnız site sahibi yapabilir).
- Kategorilerin toplu taşınması ve silme kontrolü eksiksiz çalışır hale geldi.

#### Genel görünüm
- Pano yenilendi: Kasa ve Bankalarım halkası ve aylık Tahsilat Durumu.
- Formlardaki uzun açıklamalar etiket yanındaki "?" ipucuna taşındı.
- Telefonda tablolar, kutular ve pencereler düzenlendi; pencere açıkken arka sayfa kaymaz.
- Türkçe dışındaki dillerde birçok eksik çeviri tamamlandı.

#### Süper admin
- Üyelik ödeme defteri: alınan ödeme, aylara göre ızgara, eksik tutar ve sıradaki ödeme.
- Paket yönetiminde rapor ve yönetim modülleri için "Yeni" rozeti açılıp kapatılabilir.
- Hızlı site geçiş aramasında Türkçe "İ/ı" harfleri aynı sayılır.

#### Düzeltmeler
- Gecikme sıfırlama kalıcı hale geldi; sıfırlanan gecikme yeniden hesaplanıp geri gelmez.
- Tedarikçi, personel ve gider tutarları döviz sitelerinde artık her zaman TL gösterilir.
- Avans mahsubunda hesabın tüm açık avansları sırayla kullanılır.
- İadesi yapılan tahsilat silinemez; iade silinince tutar tahsilata geri döner.
- Hesap listesindeki bakiye, işlemlerden sonra eski değerde kalmayacak şekilde güncellenir.
- Ödenmiş giderlerde vadeye "X gün kaldı" yazısı gösterilmez.
- Para kutusu 2 haneye tamamlanır (5 → 5,00); USD simgesi diğerleri gibi sağda gösterilir.
- Açılış bakiyesi ve sakin devir alacakları raporlarda doğru görünür.
- Birden fazla ekstre eşleşmesinde isim ve daireye göre doğru tahsilat bağlanır.
- Güvenlik: şifre sıfırlamada hesap ele geçirme açığı kapatıldı.

---

## v1.4 — Ekim–Kasım 2026

Kasım 2026 sürümü döviz işlemlerini, kasa ve banka ekranlarını, raporları ve koyu tema görünümünü öne çıkarıyor. Ayrıca makbuz paylaşımı ve ekstre çıktıları da geliştirildi.

#### Aidat ve tahsilat
- Sakin hesabına, site para biriminden farklı bir dövizle tahsilat alınabiliyor; kur otomatik hesaplanıyor.
- Dövizli tahsilatta borçtan düşecek tutar doğrudan yazılabiliyor.
- Dövizli tahsilatın kasası listelerde, makbuzda ve detaylarda görünüyor; banka satırında kur ve TL karşılığı da yazıyor.
- Dövizli tahsilatın bankası, kaydı silmeden değiştirilebiliyor.
- Toplu borç ekranında, gecikmeyi sıfırlarken yalnızca gecikmesi olan borçlar listeleniyor.
- Hesaba tahsilat penceresindeki tutar, sayfa yenilenmeden güncel açık borçla doluyor.
- Aidat görevi düzenlenirken oluşan mükerrer borç ve borç kaybı sorunu giderildi.

#### Hesaplar ve daireler
- Hesap detayında toplu ve tekil işlemlerden sonra sayfa kendiliğinden yenileniyor.
- Kurulumdan sonra blok eklenebiliyor, blok adı değiştirilebiliyor ve boş blok silinebiliyor.
- Hesap ekstresine ödeme bankası seçimi, banka adı, IBAN, SWIFT ve adres bilgisi eklendi.
- Ekstre çıktısı 7 dilden birinde alınabiliyor.
- Siteye kısa kod tanımlanabiliyor; ekstrede kırmızı renkli ödeme açıklama kodu yer alıyor.
- Genel arama banka ödeme kodunu tanıyor ve Enter ile tahsilat ekranını açıyor.

#### Kasa ve banka
- Kasa ve banka hareketlerine en fazla 3 dekont eklenebiliyor.
- Kasa bakiyesi kontrolü ve eksiye düşme uyarısı eklendi.
- Banka masrafı ve faiz gelirinde tutar, tarih ve açıklama düzenlenebiliyor.
- Gider ödemeleri toplu seçilerek silinebiliyor; ödeme detayında kasa/banka ve açıklama değiştirilebiliyor.
- Döviz bozdurmada seçilen tarihe göre TCMB kuru kullanılıyor; yapılan bozdurma geri alınabiliyor.
- Kasa detayında yeni işlem paneli geldi; özet kartları para birimine göre gösteriliyor.

#### Raporlar
- Yeni raporlar: Alınan Para Dökümü, Aylık Gelir-Gider tablosu ve Devir ve Yıl Sonu Dosyası.
- Devir dosyasında sakin listesi, borç ve avans sayfaları yer alıyor; dosya site adıyla indiriliyor.
- Günsonu raporunda tahsilat ve ödeme dışındaki kasa hareketleri ayrı bölümde gösteriliyor.
- Şirket kasa hareketleri raporu varsayılan olarak bu ayı gösteriyor; banka faiz geliri ve devirler de eklendi.
- Banka ekstresi çıktılarının başlığında IBAN ve SWIFT yazıyor.
- Ana paneldeki grafik ve "bu ay" kartı bilançoyla aynı hesabı kullanıyor.
- Rapor ve yönetim sayfalarında sütun veya liste görünümü seçilebiliyor.

#### Bildirim, SMS ve e-posta
- Tahsilat makbuzu PDF ekli e-posta veya WhatsApp ile gönderilebiliyor; gönderim geçmişi tutuluyor.
- WhatsApp gönderimi uygulamada ya da WhatsApp Web'de açılabiliyor.

#### Güvenlik
- Yanlış şifre kilidi, ayarlanan süre kadar sürüyor; deneme sayısı ve süre süper admin tarafından belirleniyor.
- Toplu hesap işlemlerinde izin kontrolü eklendi; denetçi işlem detayını görebiliyor.

#### Süper admin
- Hızlı fiyat teklifi hazırlanabiliyor; logolu PDF çıktısı alınıyor, WhatsApp ile paylaşılabiliyor.
- Süresi dolmuş demo hesapları iz bırakmadan tek tek veya toplu temizlenebiliyor.
- Üyelik gelir sayfasına ücretli/deneme filtresi geldi.
- Geçmiş döviz kurları (alış/satış) sayfası eklendi.

#### Düzeltmeler
- Koyu temada birçok ekranda beyaz kalan başlıklar, kartlar, pencereler ve satırlar okunur hale getirildi.
- Gider ödemesi açıklamalarında tekrar eden "Gider ödemesi:" öneki gizlendi.
- Dövizli tahsilatlar günsonu, işletme defteri ve tahsilat raporlarında doğru sayılıyor.
- Kısmen dağıtılan tahsilatlar raporlarda tam tutarıyla görünüyor.
- Kasa detay tablosunun yüklenmemesi sorunu giderildi.
- Site seçim aramasında Türkçe "I" harfleri doğru eşleşiyor.
- Giriş, sakin paneli, hesap, aidat, menü ve kasa ekranlarındaki eksik ve bozuk çeviriler düzeltildi.
- Site sıfırlama ve silmede dekont ve diğer dosyalar da diskten siliniyor.
- Sitede anket yoksa Katılım Raporu düğmesi gizleniyor.

---

## v1.3 — Eylül 2026

Eylül 2026 sürümünde arama motorlarında daha görünür olmak için tanıtım sitesi genişletildi ve mobil uygulamaya hazırlık yapıldı.

#### Tanıtım sitesi ve blog
- Site yönetim, aidat takip ve apartman yönetim programı sayfaları 2.400 kelimeyi aşan zengin içeriğe kavuştu.
- "Excel'e alternatif apartman yönetimi" ve "en iyi site yönetim programı" karşılaştırma sayfaları eklendi.
- Eski blog kategori adresleri yeni adreslere yönlendiriliyor.
- Yeni sayfalar İngilizce karşılıklarıyla yayınlandı.

#### Mobil uygulama
- Android uygulaması için süper admin ayar sayfası eklendi (varsayılan kapalı).
- Android ziyaretçilere uygulama indirme bandı gösterilebiliyor.
- Uygulama içi ziyaretler için istatistik ekranı geldi: günlük grafik, en çok bakılan sayfalar, sürüm dağılımı.
- Ayar sayfasında aktif cihazlar ve son 30 günlük özet görülebiliyor.

#### Düzeltmeler
- İstatistik ekranındaki gün sayısı gösterimi düzeltildi.

---

## v1.2 — Ağustos 2026

Ağustos 2026 sürümünde tanıtım sitesindeki dilekçe ve blog içerikleri genişledi, süper admin için kullanıcı geçişi ve veri kontrol ekranları geldi. Bildirimler ve demo akışı da iyileştirildi.

#### Tanıtım sitesi ve blog
- Dilekçe sayısı 26'dan 59'a çıktı; bir dilekçe sayfasından birden fazla şablon ayrı ayrı indirilebiliyor.
- Blog ve dilekçe sayfalarına sık sorulan sorular bölümü eklendi.
- Blog kapak görselleri için üretim ve galeri ekranı geldi.
- İngilizce sayfalarda kalan Türkçe metinler düzeltildi, 53 eksik çeviri tamamlandı.
- Blog kapak görsellerinin eski kalması sorunu kalıcı olarak çözüldü.
- Sayfa altındaki "Faydalı oldu mu?" düğmesinin görünümü düzeltildi.

#### Süper admin
- Üst menüden hızlı kullanıcı ve siteye geçiş yapılabiliyor; süper admin oturumu korunuyor.
- Veri tutarlılığı kontrol ekranı eklendi (yalnızca görüntüleme).
- Ekranın köşesinde çıkan bildirimler yenilendi; konumları ayarlardan seçilebiliyor.
- Hata oluşunca süper admine bilgi e-postası gidiyor.
- Aktivite detayı PDF olarak indirilip yazdırılabiliyor.

#### Kasa ve banka
- Kasalar arası transferde bakiye aşımı uyarısı ve kaynak bakiye bilgisi eklendi.

#### Hesaplar ve daireler
- Daire detayında sakin kartından Değiştir ve Çıkart yapılabiliyor.
- Hesap detayında "Son İşlemler" artık hareket kayıtlarını da gösteriyor ve tıklanınca ayrıntı açılıyor.

#### Raporlar
- Borç durumu raporunda açık avans durumu uyarı rozetiyle gösteriliyor.

#### Bildirim, SMS ve e-posta
- Sistem e-postaları ortak bir kalıp (logo ve alt bilgi) ile gönderiliyor.
- Toplu işlemler sayfası açılınca liste kendiliğinden yükleniyor.

#### Demo
- Demo erişim bağlantısı süresi ve yenileme akışı düzenlendi; telefon numarası zorunlu oldu.
- Demo verilerindeki tarih ve telefon uyumsuzlukları giderildi.

#### Düzeltmeler
- Süper adminin "Site Yönetimine Dön" düğmesi son çalışılan siteye dönüyor, döngü hatası giderildi.
- Gider kayıtlarındaki işlem tipi adı eski sistemle uyumlu hale getirildi.
- Gider evrakı yüklerken görülen hata düzeltildi.
- Demo erişim bağlantısındaki hata giderildi.
- Mobilde uzun isimlerin taşması ve profil resmi hizası düzeltildi.

---

## v1.1 — Temmuz 2026

Temmuz 2026 sürümünde tanıtım sitesi ve yardım merkezi İngilizce olarak da yayına girdi. Panele hızlı arama, son bakılanlar ve hızlı işlem düğmesi geldi. Raporlar, yedekleme ve canlı demo talebi sistemi geliştirildi.

#### Tanıtım sitesi ve blog
- Tanıtım sitesi, blog yazıları ve yardım merkezi Türkçe ve İngilizce olarak yayınlanıyor.
- Tüm blog yazıları İngilizceye çevrildi; yazılar Türkçe ve İngilizce birlikte yayına alınıyor.
- Arama motorları için sayfa bağlantıları ve site haritası iki dile göre düzenlendi.
- Ana sayfa adresindeki hata ve eksik iki hesaplama aracı site haritasına eklendi.
- Fiyatlandırma sayfasındaki arama motoru uyarısı giderildi.

#### Demo
- Ziyaretçiler için "Ücretsiz Demo" talep formu ve onay akışı kuruldu; form üç alana indirildi.
- Demo hesapları süre dolunca otomatik temizleniyor.
- Demo ortamında yanlış kayıt yapılmaması için koruma ve açıklama notları eklendi.

#### Hızlı erişim ve arama
- Ctrl+K ile hesap, daire ve sayfalarda hızlı arama yapılabiliyor; sonuçlardan doğrudan tahsilat başlatılabiliyor.
- Üst menüye "Son Bakılanlar" listesi eklendi (Ctrl+/ ile açılır).
- Sayfa köşesine hızlı işlem düğmesi geldi; sayfadan ayrılmadan tahsilat ve gider girilebiliyor.
- Mobilde üst menüye arama simgesi eklendi.

#### Aidat ve tahsilat
- Tahsilat ve gider listelerinde filtreler sayfa yenilense de korunuyor.
- Toplu borç işlemlerinde "Faiz Aç" gecikmeyi beklemeden anında hesaplıyor.
- Tahsilat detay sayfası mobilde daha düzenli görünüyor.

#### Hesaplar ve daireler
- Hesap ve daire detay sayfaları yenilendi: sakin kartları ve özet bandı geldi.
- Hesap listesinde istenen kolonlar gizlenip gösterilebiliyor; seçim hatırlanıyor.
- Hesap detayında "Son İşlemler" sekmesi eklendi.
- Listeye toplu hesap ekleme penceresi eklendi.

#### Raporlar
- Rapor listelerinde son eklenen kayıt üstte görünüyor.
- Borç durumu raporunda sakin isimleri gösterilebilir, maskelenebilir veya kolon gizlenebilir; bu seçenek 9 rapora yayıldı.
- Borç durumu raporunda vade durumu ve kategori filtresi eklendi.
- Daire numaraları 1, 2, 3, 10, 11 şeklinde doğal sırayla listeleniyor.
- Tahakkuk raporuna kategori filtresi eklendi; tek blok varsa blok filtresi gizleniyor.
- İşletme defterine devir seçeneği eklendi.
- Bilanço kategori penceresinden ilgili hareket kaydına gidilebiliyor.
- Açık avansı olan sakinlerin yanında uyarı rozeti görünüyor.
- Tarih seçici mobilde ve koyu temada düzeltildi.

#### Bildirim, SMS ve e-posta
- Borç bildirimlerinde "Tüm Dönemler" seçeneği eklendi; e-posta ve evrakta varsayılan "Güncel Borç" oldu.
- Giden e-postalara site yöneticisinin adresi yanıt adresi olarak ekleniyor.

#### Güvenlik
- SMS doğrulama kodunun art arda istenmesi engellendi.
- Yedek alma ve geri yükleme işlemleri tekrar doğrulama (tek kullanımlık kod) istiyor.

#### Süper admin
- Haftalık tam sistem yedeği ve yönetim paneli eklendi.
- Şirketler arası karşılaştırma ekranı ve çoklu site karşılaştırma paneli geldi.
- Aktif oturumlar ve ziyaretçi/arama motoru botları izlenebiliyor.
- Yeni kayıt olunca süper admine bilgi e-postası gidiyor.
- Tanıtım sitesi Türkçe ve İngilizce metinleri panelden yönetilebiliyor.
- Demo taleplerinde WhatsApp ile paylaşım düğmesi eklendi.

#### Yönetim
- Duyuru okunma ve anket katılım raporları eklendi.

#### Düzeltmeler
- Birkaç raporda veritabanı sürümünden kaynaklanan hata giderildi.
- Panoda geciken hesap ve borç sayıları doğru hesaplanıyor.
- Tahsilat penceresinde tutar yuvarlama ve eksik filtre hataları düzeltildi.
- Kategori sayaçları ile detay listesi arasındaki tutarsızlık giderildi.
- Tablo alt satırı (sayfalama) tek satırda ve mobilde açılır sayfa seçimiyle düzenlendi.
- Mobilde pencereler açılırken menünün arkada kalması ve klavyenin kendiliğinden açılması düzeltildi.
- Koyu temada rapor başlık kartları ve PDF dosya adları iyileştirildi.
- Çift tıklamayla aynı formun iki kez gönderilmesi engellendi.

---

## v1.0 — Mayıs–Haziran 2026 · Yeni sisteme geçiş

Apt Yönet, Mayıs–Haziran 2026 arasında baştan yazılarak tamamen yeni bir sisteme taşındı. Aidat, tahsilat, kasa, hesaplar, raporlar ve yönetim modüllerinin hepsi yenilendi; sakinler için ayrı bir panel, çoklu dil desteği ve daha güçlü güvenlik eklendi. Bu sürüm, yeni sisteme geçişin ilk büyük sürümüdür.

#### Aidat ve tahsilat
- Tahsilat makbuzu 5 dilde yazdırılabiliyor; dosya adı otomatik oluşuyor.
- Seçmeli tahsilat: ödenecek borçları kendiniz işaretleyip tek tutarla kapatabiliyorsunuz.
- Hesaba tahsilat, borçları en eski vadeden başlayarak ve önce gecikme tutarını kapatarak dağıtıyor.
- Tek bir borca tahsilat yapılabiliyor; açıklama tek tıkla borçtan otomatik doluyor.
- Fazla yatan tutar avans olarak hesapta kalıyor.
- Kısmi ödemeler borç satırında ve detayda "Ödenen" ile "Toplam" olarak ayrı gösteriliyor.
- Tahsilat silindiğinde kapanan borçlar yeniden açılıyor.
- Gecikme faizi her gün otomatik hesaplanıyor; isterseniz gecikmeyi el ile de belirleyebiliyorsunuz.
- Aidat ve gider ekranlarında yeni nesil özet kartları ve daha okunaklı tablolar var.
- Toplu borç aktarma ve toplu kategori değiştirme eklendi.

#### Hesaplar ve daireler
- Sakin, kat maliki, kiracı, tedarikçi ve personel hesapları tek yerden yönetiliyor.
- Hesap listesinde borç ve alacağa göre renkli satırlar, süzgeçler ve anlık arama var.
- Excel ile toplu hesap ekleme: önce siteye özel şablonu indirip doldurup yüklüyorsunuz.
- Daire detayında malik/kiracı atama, yer değiştirme, daireden çıkış ve eski sakini geri getirme yapılabiliyor.
- Yabancı sakinler için ülke ve telefon kodu desteği eklendi; telefon numaraları tüm ülkelerde doğru kaydediliyor.
- Tedarikçilere seçili borçlardan indirim uygulanabiliyor.
- Hesap detayından tek tıkla SMS gönderilebiliyor.

#### Kasa ve banka
- Kasa ve banka hesapları için ekleme, hareket girişi, transfer ve döviz bozdurma tamamlandı.
- Banka masrafı ve banka faiz geliri ayrı kayıt olarak girilebiliyor.
- Yanlış yapılan transfer iade edilebiliyor.
- Kasa hareketlerinde süzgeç, IBAN kopyalama ve kategori düzenleme eklendi.
- Giderler sayfasından banka masrafı hızlıca eklenebiliyor.
- Gider ödemeleri için de makbuz basılabiliyor.

#### Raporlar
- Bilanço (detay ve özet), işletme defteri, kasa-banka ekstresi ve cari hesap ekstresi hazır.
- Tahsilat, ödeme, tahakkuk, borç durumu ve alacak durumu raporları eklendi.
- Borç yaşlandırma ve kronik borçlu raporu, aylık yönetim özeti ve şeffaflık raporu eklendi.
- Hazirun, hane, daire, demirbaş ve kullanıcı giriş raporları kullanılabiliyor.
- Tüm raporlar PDF, Excel ve yazdır olarak alınabiliyor.
- Şirket sahipleri için tüm siteleri kapsayan günsonu, kasa hareketleri, site borç durumu ve gecikme tahsilatı raporları var.
- Para akışı bölümü gelir, gider, banka masrafı ve faiz geliri olarak ayrıldı.

#### Yönetim modülleri
- Duyuru, anket, karar defteri, mizan ve toplantı modülleri tamamlandı.
- Destek talepleri, telefon rehberi, araçlar, demirbaşlar ve periyodik bakım eklendi.
- Puantaj, sayaç takibi, takvim, galeri ve blog modülleri çalışıyor.
- İcra takibi eklendi; arabuluculuk, feragat ve kapanma sebebi de kayıt altına alınıyor.
- Bütçe modülü: bütçe hazırlama, revize, onaylama ve PDF çıktısı; sakinler isterse salt okunur görebiliyor.
- Toplu SMS, e-posta ve evrak bildirimi gönderimi yapılabiliyor.
- Bildirimlerde şablon kullanılabiliyor ve gönderim öncesi önizleme görülebiliyor.
- Silinen duyuru, anket ve bakım kayıtları çöp kutusundan geri alınabiliyor.

#### Ana panel
- Yöneticiler için özelleştirilebilir ana panel: kutucuklar taşınabiliyor, boyutu ayarlanabiliyor.
- Finansal özet, grafikler ve son işlem listeleri ana panelde gösteriliyor.
- Şirket sahipleri için tüm siteleri tek bakışta gösteren genel bakış paneli geldi.
- Sistem duyuruları ana panelde bildirim olarak görünüyor.

#### Sakin paneli
- Sakinler borçlarını, ekstrelerini ve tahsilatlarını panelden görebiliyor.
- Duyuru, anket, galeri, araç ve demirbaş sayfaları sakinler için açıldı.
- Sakinler site yönetimine destek talebi, öneri veya şikayet iletebiliyor.
- İlk girişte kısa bir tanıtım turu gösteriliyor.
- Kişisel veriler korunuyor: komşuların telefon ve isimleri gizli tutuluyor.
- Telefondan rahat kullanım için sayfalar yeniden düzenlendi.

#### Çoklu dil
- Panel Türkçe, İngilizce, Almanca, Rusça, Norveççe, Arapça ve Azerice olarak kullanılabiliyor.
- Duyuru ve anketler birden fazla dilde hazırlanabiliyor.
- Raporlar, makbuzlar ve bildirim şablonları kullanıcının diline göre çıkıyor.
- Mesajlar, her sakine kendi dilinde gönderiliyor.

#### Güvenlik
- İki aşamalı doğrulama eklendi: kimlik doğrulama uygulamasıyla giriş, yedek kodlar ve güvenilen cihazlar.
- Hassas işlemlerde şifre veya doğrulama kodu yeniden isteniyor.
- Aktif oturumlar görüntülenip tek tek kapatılabiliyor.
- Şifre sıfırlama SMS veya e-posta ile yapılabiliyor; yeni şifre kuralı sadeleştirildi.
- Yönetici ve denetçiler için ayrıntılı yetki sistemi geldi.
- Hangi işlemin kim tarafından yapıldığı kayıt altına alınıyor; yönetici bu kayıtları görebiliyor.
- Üyelik iptalinde veriler güvenli şekilde siliniyor.

#### Üyelik ve SMS
- Üyelik planları, fiyatlandırma, makbuz ve ödeme bilgileri sayfası hazır.
- Deneme süresi ve ücretsiz kullanım seçenekleri ayarlanabiliyor.
- SMS paketi satın alma, sipariş takibi ve onay süreci eklendi.
- SMS kredisi hesabınızdan düşüyor; bakiyenizi görebiliyorsunuz.

#### Süper admin
- Kullanıcı yönetimi, sistem ayarları ve otomatik görevlerin takibi tek ekranda.
- Yedekleme, geri yükleme ve sistem sağlığı kontrolü eklendi.
- Otomatik e-posta şablonları panelden düzenlenebiliyor.
- Bakım modu ve sistem logosu yönetimi eklendi.
- Üyelik gelir özeti ve kullanıcıya özel fiyat tanımlama yapılabiliyor.
- Sistem duyurusu yayınlanıp okunma durumu takip edilebiliyor.

#### Tanıtım sitesi
- Blog, dilekçe ve şablon sayfaları yayında; dilekçeler PDF veya Word olarak indirilebiliyor.
- Yardım merkezi ve ücretsiz hesaplama araçları (aidat gecikme, tapu harcı, kapıcı maaşı vb.) eklendi.
- Arama motorları için sayfalar iyileştirildi; çerez onay bildirimi geldi.
- Mobil menü ve sayfa geçişleri telefonlarda daha rahat çalışıyor.

#### Düzeltmeler
- Kısmi ödemelerde son borcun fazladan açık kalmasına yol açan hesaplama hatası düzeltildi.
- Tahsilatta virgüllü tutarların yanlış büyümesi giderildi.
- Bir sitenin verisinin başka sitede görünebildiği durumlar kapatıldı.
- Rapor ve listelerde para birimi (₺, €, $) doğru gösteriliyor.
- Telefonlarda tablo, filtre, menü ve pencere taşmaları giderildi.
- Karanlık temada okunmayan alanlar düzeltildi.
- Kayıt, giriş ve şifre sıfırlama akışlarındaki takılmalar giderildi.
- Pencerelerin ikinci açılışta boş gelmesi düzeltildi.
- Bazı sayfalarda yanlış dilde çıkan metinler düzeltildi.
- Bilanço ve raporlarda eksik veya hatalı çıkan kalemler düzeltildi.
