# Hafta 12 · Poll Everywhere soru seti (11 Aralık; diziler II)

Öğretim üyesi notu (siteye girmez). Ders 60 dakikalık shot akışıyla, yedi desteyle işleniyor (`docs/hafta-12-ders-senaryosu.md`); sorular akışa göre yerleşti: bulmaca → 1. deste (`varMi` tuzağı) → 3. deste (taşma) → 4. deste (takma ad ve kopya) → 5. deste (karşılaştırma sayısı) → Hata Avı → kapanış. Toplam 7 soru (kapanış iki parçalı; 6. soru zaman kalırsa); ★ işaretliler en etkilileri. Her iki şubede aynı set; sonuçları ayrı kaydet. Bütün çıktılar `content/weeks/hafta-12.mdx` içindeki kodlarla aynıdır.

---

## Bulmaca (üç soru yansıtılıp iki dakikalık ikili konuşma bittikten sonra, cevap açılmadan önce, 7. dk)

**1. Çoktan seçmeli: 140 kişilik liste numaraya göre sıralı. Her bakışta tek bir satır okuyabiliyorsunuz. Bir numaranın listede olup olmadığını anlamak için en kötü durumda kaç bakış yeter?**
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra tahtada say)
- 140
- 70
- 14
- 8
Not: Dördüncü şık doğru: **8.** Ortadaki satıra bakmak kalan adayların yarısını eler; tahtada yarıya indirerek yaz: 140, 70, 35, 17, 8, 4, 2, 1. "140" diyenler listenin sıralı olmasından yararlanmıyor; karışık listenin cevabını veriyorlar. "70" diyenler doğru fikrin ilk adımını bulmuş ama orada durmuş: "Ortaya bir kez baktınız, yarısını elediniz. Kalan yetmiş için neden aynı şeyi yapmıyorsunuz?" "14" diyenler bir sezgiyle ("onda biri") cevap veriyor; yarıya indirmeyi tahtada birlikte sayın. Sonuç ekrandayken üçüncü soruya geç: "Bir milyar kişilik listede?" Tahminleri sözlü al, sonra söyle: 30. Yedinci haftanın sayı tahmin oyununu hatırlat.

## 1. deste, `varMi` tuzağı ("Numara listede mi?" kutusu çalıştırıldıktan sonra, mülakat kartının kodu yansıtılıp bir dakikalık sessiz çalışma bittikten sonra, Run'dan önce, 13. dk)

**2. ★ Çoktan seçmeli: Dizi `{417, 203, 588}` iken `varMi(dizi, 417)`, `varMi(dizi, 203)` ve `varMi(dizi, 588)` çağrıları sırasıyla ne döndürür?**
```java
static boolean varMi(int[] d, int hedef) {
    for (int i = 0; i < d.length; i++) {
        if (d[i] == hedef) {
            return true;
        } else {
            return false;
        }
    }
    return false;
}
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- true true true
- true false false
- true true false
- false false false
Not: İkinci şık doğru: `true false false`. Metot ilk turda her iki dalda da `return` ile bitiyor ve döngü ikinci kutuya hiç ulaşmıyor; gerçekte cevapladığı soru "hedef dizinin ilk elemanı mı?" sorusu. "true true true" diyenler kodu okumuyor, niyeti okuyor; dersin hedef grubu bu. İlk turu tahtada 203 için izlet: `d[0]` 417, eşit değil, `else`, `return false`. "İkinci tura geçilen bir durum var mı?" "true true false" diyenler son elemanda bir sınır hatası arıyor; geçen haftanın `<=` alışkanlığı, yerinde bir şüphe ama burada koşul doğru. "false false false" diyenler en sondaki `return false;` satırına bakıyor. Sonra `else` dalını sil ve yeniden çalıştır: `true true true`. Sabit cümleyi sınıfa söylet: **Var demek için bir örnek yeter, yok demek için hepsine bakmak gerekir.** Bu yüzdeyi lab sorumlu hocasına ilet; aynı hata Lab 12'de karşılarına çıkacak.

## 3. deste, taşma (Fikir karesi okunduktan sonra, "Ortayı bulurken taşmak" kutusu yansıtılmış ama Run edilmeden önce, 27. dk)

**3. ★ Çoktan seçmeli: `Hatali orta:` yazısının yanına ne yazılır?**
```java
int alt = 1500000000;
int ust = 2000000000;

int hatali = (alt + ust) / 2;

System.out.println("Hatali orta: " + hatali);
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- 1750000000
- 3500000000
- Eksi bir sayı
- Program hata verip durur
Not: Üçüncü şık doğru: Program `Hatali orta: -397483648` yazar. `alt + ust` üç buçuk milyar eder, `int`'in tavanı olan 2.147.483.647'yi aşar ve `-794967296`'ya döner; ikiye bölününce eksi bir orta çıkar. "1750000000" diyenler matematiği doğru yapıyor ama bilgisayarın kutusunun sınırını unutuyor; üçüncü haftanın taşma dersine bağla. "3500000000" diyenler bölmeyi atlamış. "Program hata verip durur" diyenlerin yüzdesini özellikle oku: **Taşma sessizdir**; Java uyarmaz, yanlış sayıyla devam eder. Hata ancak bu sayı bir dizinin indeksi olarak kullanıldığında, geçen haftanın `ArrayIndexOutOfBoundsException` mesajıyla görünür. Sonra kutunun tamamını çalıştır ve doğru yazımı göster: `alt + (ust - alt) / 2` → `1750000000`. Bloch'a dön: "Dokuz yıl kimse görmedi, çünkü kimsenin bir milyar elemanlı dizisi yoktu."

## 4. deste, takma ad ve kopya (ipli etkinlikten sonra, "Takma ad mı, kopya mı?" kutusu yansıtılmış ama Run edilmeden önce, 34. dk)

**4. Çoktan seçmeli: İlk `println` satırı `Kopyalar degisti, asil:` yazısının yanına ne yazar?**
```java
int[] asil = {72, 45, 88};

int[] takmaAd = asil;
int[] kopya = kopyala(asil);
int[] hazir = Arrays.copyOf(asil, asil.length);

kopya[0] = 0;
hazir[1] = 0;
System.out.println("Kopyalar degisti, asil: " + Arrays.toString(asil));
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- [72, 45, 88]
- [0, 45, 88]
- [0, 0, 88]
- [I@ ile başlayan bir yazı
Not: Birinci şık doğru: `[72, 45, 88]`. İki kopya da kendi dizisine sahip; onlara yazılan sıfırlar asıl diziye ulaşmaz. "[0, 0, 88]" diyenler geçen haftanın dersini fazla genelliyor: "Dizilerde her değişiklik herkese yansır." Tahtadaki ipli resme dön: `kopya`'nın ipi tahtanın öbür ucundaki diziye gidiyor. "[0, 45, 88]" diyenler elle yazılan kopyaya güvenmiyor ama hazır metoda güveniyor (ya da tersi); `kopyala`'nın gövdesindeki `new` satırını göster. "[I@" diyenler geçen haftayı iyi hatırlıyor: Dizi doğrudan yazdırılsaydı öyle olurdu; `Arrays.toString` içini yazıya çeviriyor. Hemen ardından ikinci satırı sor (sözlü): "Şimdi `takmaAd[2] = 0;` yazıyoruz; asıl ne oldu?" Run: `[72, 45, 0]`. Sınama kuralını söyle: Kopyanın bir kutusunu değiştir, aslını yazdır.

## 5. deste, karşılaştırma sayısı (altı gönüllüyle sıralama ve "Tur tur sıralama" kutusu bittikten sonra, formül tahtaya yazılmadan önce, 43. dk)

**5. ★ Çoktan seçmeli: Seçmeli sıralama altı elemanlı bir diziyi sıralarken toplam kaç karşılaştırma yapar?**
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra tahtada topla)
- 5
- 15
- 30
- 36
Not: İkinci şık doğru: **15.** Birinci turda 5, sonra 4, 3, 2 ve 1 karşılaştırma. Sınıfın karşılaştırma sayan yarısının bulduğu sayıyla karşılaştır. "5" diyenler tur sayısını ya da takasları sayıyor; iki sayıyı tahtada ayır: en fazla 5 takas, 15 karşılaştırma. "36" diyenler altı kere altı diyor, "30" diyenler altı kere beş; ikisi de doğru yolda ama her turda kalan kısmın küçüldüğünü ve her çiftin bir kez karşılaştırıldığını atlıyor. Formülü yaz: n çarpı (n - 1) bölü 2. Ardından sözlü sor: "Dizi baştan sıralı verilseydi?" Cevap yine 15; seçmeli sıralama dizinin durumuna bakmaz. Buradan Obama'ya ilk dönüşü yap: "n kendisiyle çarpılıyor; bir milyon için hesabı altıncı destede yapacağız."

## Hata Avı (zaman kalırsa; 7. deste bittikten sonra, üçüncü satır boş sekmeye yazılıp Run edilmeden önce, 55. dk)

**6. Çoktan seçmeli: Bu satır ekrana ne yazar?**
```java
int[] karisik = {9, 7, 2};
System.out.println(Arrays.binarySearch(karisik, 9));
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- 0
- -1
- Eksi başka bir sayı
- Program hata verip durur
Not: Üçüncü şık doğru: Program `-4` yazar. 9 dizinin ilk kutusunda durduğu halde metot onu bulamaz, çünkü dizi sıralı değil ve ikili arama yanlış yarıya gidiyor. "0" diyenler metodun doğrusal arama gibi davrandığını varsayıyor; 2. destedeki yer değiştiren iki gönüllüyü hatırlat. "Program hata verip durur" diyenlere: Hata mesajı yok, uyarı yok; yalnızca yanlış bir cevap. "-1" diyenler doğru fikre çok yakın; buradan ikinci dersi çıkar: `Arrays.binarySearch` bulamadığında her zaman -1 değil, **eksi bir sayı** döndürür; sonuç `< 0` ile sınanır. Zaman yoksa bu soru atlanır; Hata Avı eve kalır.

## Kapanış (kapanış duyurularından önce, 57. dk)

**7a. Çoktan seçmeli (çoklu seçim): Bugün hangi deste hâlâ bulanık? En fazla iki tane seçin.**
Tür: Multiple Choice · Çoklu seçim (en fazla 2) · Sonuç hemen açık
- 1 Doğrusal arama ve -1
- 2 İkili arama: alt, ust, orta
- 3 Taşma ve üç sınır kararı
- 4 Gerçek kopya ve dizi döndüren metot
- 5 Seçmeli sıralama
- 6 Arrays.sort ve karşılaştırma sayısı
- 7 Portfolyoda arama ve sıralı kopya
- Hiçbiri, hepsi net
Not: En çok işaretlenen iki desteyi yüksek sesle söyle. 2. ya da 3. deste yüksek çıkarsa beklenen bir şey: "İkili aramayı bir kez ezberden kağıda yazın ve tek elemanlı diziyle sınayın; Lab 12'de kendiniz yazacaksınız." 5. deste yüksek çıkarsa: "Kod kutusunun beş satırlık çıktısını kağıtta kendiniz üretin; VisuAlgo'da Selection Sort'u izleyin." Sonucu lab sorumlu hocasına ilet. 6. deste yüksek çıkarsa sakinleştir: "Quicksort'un içini bu dönem yazmıyorsunuz; bilmeniz gereken, iş miktarının yönteme göre binlerce kat değiştiği." 7. deste yüksek çıkarsa 7b'nin cevaplarıyla birlikte oku.

**7b. ★ Açık uçlu: KT3'e yedi gün var. Tek cümleyle: Uygulamanızda şu an eksik olan ya da takıldığınız şey ne?**
Tür: Open-Ended (Text Wall) · Anonim
Not: Bu duvar KT3 haftasının desteğini belirliyor; aynı gün oku ve kümele. Beklenen kümeler: "diziyi nereye tanımlayacağım", "metoda nasıl vereceğim", "girdi doğrulama metodu", "menüyü metotlara bölmek", "henüz başlamadım". En sık geçen iki engel için Pazartesi kısa bir duyuru yaz ya da 13. haftanın açılışına iki dakikalık canlı bir örnek koy. "Henüz başlamadım" kümesi büyükse derste yalnızca şunu söyle: "Yedi gün yeter; bugün diziyi ve sayacı ekleyin, yarın tek bir metot yazın." Tartışmaya girme. Sonucun özetini lab sorumlu hocasına ilet; Lab 12'de bitirenler portfolyoya dönecek.

---

### Kurulum ipuçları

- 1., 2., 3., 4., 5. ve 6. sorularda "Show results" kapalı başlasın; önce oy, sonra Run ya da tahtada sayım, sonra sonuç. 7a sonuç açık.
- Bütün kod bloklarını Poll Everywhere'e görsel olarak ekle (metin olarak girilirse girintiler bozulur).
- 1. soruyu iki dakikalık ikili konuşma **bittikten sonra** aç; bulmacanın açılır cevabı oylama bitene kadar kapalı kalsın.
- 2. soruyu bir dakikalık sessiz çalışma bittikten sonra aç; mülakat kartının cevabı sayfada açılır kutuda duruyor, oylama bitene kadar açma.
- 3. soruda kutunun `hint` metni ve çıktı satırları yansıda görünmesin; kodu OnlineGDB sekmesinden göster.
- 4. soruyu ipli etkinlikten sonra aç; ikinci `println` satırını sözlü sor, ayrı oylama açma.
- 5. soruyu formül tahtaya yazılmadan **önce** aç; sınıfın sayan yarısının bulduğu sayıyı oylamadan sonra söylet.
- 7a'da çoklu seçim açık ve "en fazla 2 seçim" sınırı konmuş olsun; 7b'de küfür filtresini aç.
- 1. sorunun "70" ve "140", 2. sorunun "true true true", 3. sorunun "1750000000" ve "hata verip durur", 4. sorunun "[0, 0, 88]", 5. sorunun "30" ve "36", 6. sorunun "0" yüzdelerini iki şube için ayrı kaydet; 2. ve 4. soruların sonuçlarını lab sorumlu hocasına ilet.
- Geçen haftanın Poll 5 sonucunu ("3 7" ve "55 7" yüzdeleri) derse girmeden önce her iki şube için ayrı ayrı bir kağıda yaz; 4. desteyi açarken ve 4. sorunun sonucunu yorumlarken kullanılacak.
- İnternet yoksa: Şıkları tahtaya yaz, el kaldırt, sayıları senaryo belgesinin kenarına not et; 7b'yi küçük kağıtlara yazdırıp çıkışta topla.
