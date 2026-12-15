# Hafta 13 · Poll Everywhere soru seti (18 Aralık; çok boyutlu diziler)

Öğretim üyesi notu (siteye girmez). Ders 60 dakikalık shot akışıyla, yedi desteyle işleniyor (`docs/hafta-13-ders-senaryosu.md`); sorular akışa göre yerleşti: bulmaca → 1. deste (satır ve sütun sınırı) → 3. deste (`topla` hatası) → 5. deste (köşedeki komşular) → 6. deste (sudoku takası) → Hata Avı → kapanış. Toplam 7 soru (kapanış iki parçalı; 6. soru zaman kalırsa; 7b, 7. destenin içinde açılır); ★ işaretliler en etkilileri. Her iki şubede aynı set; sonuçları ayrı kaydet. Bütün çıktılar `content/weeks/hafta-13.mdx` içindeki kodlarla aynıdır.

---

## Bulmaca (üç soru yansıtılıp iki dakikalık ikili konuşma bittikten sonra, cevap açılmadan önce, 7. dk)

**1. Çoktan seçmeli: Üç öğrencinin dörder notu tek sıraya dizildi. İkinci öğrencinin üçüncü sınav notu hangi indekste duruyor?**
```java
int[] notlar = {72, 45, 88, 60,   95, 31, 77, 54,   66, 80, 49, 91};
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra tahtada say)
- 5
- 6
- 7
- 9
Not: İkinci şık doğru: **6**, yani 77. Tahtadaki dizide parmakla say: Birinci öğrenci 0, 1, 2 ve 3 numaralı kutuları kaplıyor; ikinci öğrenci 4'ten başlıyor; üçüncü sınavı 4, 5, **6**. "7" diyenler saymaya birden başlıyor: "ikinci öğrenci, üçüncü sınav" sözünü doğrudan sayıya çevirip 1 çarpı 4 artı 3 yapıyorlar; on birinci haftanın sıfırdan sayma dersine bağla. "5" diyenler ya öğrenciyi ya sınavı bir eksik sayıyor. "9" diyenler satır ile sütunu yer değiştirmiş (2 çarpı 4 artı 1); bu yüzdeyi özellikle not et, günün ana yanılgısı bu. Sonuç ekrandayken formülü sınıftan çıkar: `s * 4 + k`. Sonra tersini sözlü sor: "7 numaralı kutu kimin hangi sınavı?" → `7 / 4` bir, `7 % 4` üç: ikinci öğrencinin dördüncü sınavı, 54.

## 1. deste, satır ve sütun sınırı ("İlk tablonuz" kutusu çalıştırıldıktan sonra, mülakat kartının satırı tahtaya yazılıp bir dakikalık sessiz çalışma bittikten sonra, 13. dk)

**2. ★ Çoktan seçmeli: Bu tabloda `m[1][2]` ve `m[2][1]` erişimlerinden hangisi geçerlidir?**
```java
int[][] m = new int[2][3];
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- İkisi de geçerli
- Yalnızca m[1][2]
- Yalnızca m[2][1]
- İkisi de geçersiz
Not: İkinci şık doğru: yalnızca `m[1][2]`. Tabloda iki satır (0 ve 1) ve üç sütun (0, 1 ve 2) var; `m[1][2]` sağ alt köşedir. `m[2][1]` için 2 numaralı satır yok; program derlenir ve `Index 2 out of bounds for length 2` mesajıyla durur. "İkisi de geçerli" diyenler altı hücre olduğunu biliyor ama indekslerin ayrı ayrı sınandığını atlıyor. "Yalnızca m[2][1]" diyenler satır ile sütunu ters okuyor: `new int[2][3]`'ü "iki sütun, üç satır" sanıyorlar; sabit cümleyi söylet: **Önce satır, sonra sütun.** "İkisi de geçersiz" diyenler son indeksi dizinin boyuyla karıştırıyor; on birinci haftanın `length - 1` dersine dön. Oylamadan sonra sözlü sor: "`m.length` kaç? `m[0].length` kaç?" → 2 ve 3. Sonra boş sekmede `m[2][1]`'i çalıştır ve mesajdaki iki sayıyı okut. Bu yüzdeyi lab sorumlu hocasına ilet.

## 3. deste, `topla` hatası ("Satır satır, hücre hücre" kutusu çalıştırıldıktan sonra, mülakat kartının kodu yansıtılıp bir dakikalık sessiz çalışma bittikten sonra, Run'dan önce, 26. dk)

**3. ★ Çoktan seçmeli: Bu metot iki satırlı, iki sütunlu bir tabloda doğru çalışıyor. `{{1, 2, 3}, {4, 5, 6}}` tablosu için ne döndürür?**
```java
static int topla(int[][] t) {
    int toplam = 0;
    for (int s = 0; s < t.length; s++) {
        for (int k = 0; k < t.length; k++) {
            toplam = toplam + t[s][k];
        }
    }
    return toplam;
}
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- 21
- 12
- 10
- Program hata verip durur
Not: İkinci şık doğru: **12.** İç döngünün koşulu `k < t.length`; sütunları gezerken satır sayısına bakıyor. İki satırlı tabloda iç döngü iki tur döner ve her satırın son hücresini atlar: 1 + 2 + 4 + 5. "21" diyenler kodu okumuyor, niyeti okuyor; dersin hedef grubu bu. İç döngünün koşulunu parmakla göster: "k neyle karşılaştırılıyor?" "10" diyenler soru metnindeki kare tablonun toplamını hatırlıyor. "Program hata verip durur" diyenler yanlış tabloya doğru cevabı veriyor: Hemen ardından üç satırlı, iki sütunlu `{{1, 2}, {3, 4}, {5, 6}}` tablosunu çalıştır; bu kez `Index 2 out of bounds for length 2` ile çöker. Aynı hata, tablonun biçimine göre iki ayrı yüz gösteriyor. Buradan açılışa dön: "12 döndürdü ve hiçbir uyarı vermedi. 65.536. satırda olan da buydu." Düzeltmeyi yaz: `k < t[s].length`. Kuralı söylet: **İki boyutlu dizi kodunu kare tabloyla sınamayın.**

## 5. deste, köşedeki komşular (ayağa kalkma etkinliğinden sonra, "Kaç komşum var?" kutusu yansıtılmış ama Run edilmeden önce, 39. dk)

**4. Çoktan seçmeli: `komsuSay(tahta, 0, 0)` çağrısı, yani sol üst köşe için metot ne döndürür?**
```java
int[][] tahta = {
    {0, 1, 0, 0},
    {0, 1, 1, 0},
    {1, 0, 0, 0},
    {0, 0, 0, 1}
};
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- 1
- 2
- 3
- Program hata verip durur
Not: İkinci şık doğru: **2.** Köşenin yalnızca üç gerçek komşusu var: sağındaki `[0][1]` (1), altındaki `[1][0]` (0) ve çaprazındaki `[1][1]` (1). "3" diyenler komşu sayısını canlı komşu sayısıyla karıştırıyor ya da ortadaki hücrenin cevabını veriyor. "1" diyenler çaprazı komşu saymıyor; diyagramdaki sekiz kareyi göster. "Program hata verip durur" diyenlerin yüzdesini oku: Kaygıları yerinde; sınır denetimi olmasaydı tam olarak bu olurdu. Run'dan sonra uzun `if` satırını göster: "Çökmedi, çünkü olmayan beş komşuya hiç bakılmadı." Sonra canlı dene: Sınır koşullarını sil, yalnızca `sayac` satırını bırak, Run: `Index -1 out of bounds for length 4`. Geri al. Hemen ardından mülakat kartını sözlü sor (`doluMu(t, -1, 0)`): Koşulların hepsi yazılmış ama program yine çöküyor; sıra yanlış. Sabit cümle: **Önce sınır, sonra hücre.**

## 6. deste, sudoku takası ("Sudoku denetçisi" kutusunda dört metot okunduktan ve ilk satır `true` çalıştırıldıktan sonra, takas satırları yansıtılmış ama son üç satır Run edilmeden önce, 47. dk)

**5. ★ Çoktan seçmeli: Geçerli bir çözümde sol üst kutunun içindeki iki hücreyi, `[0][0]` ile `[1][1]`'i takas ettik. `Sol ust kutu:` ve `Takas sonrasi gecerli mi:` yazılarının yanına sırasıyla ne yazılır?**
```java
int gecici = tahta[0][0];
tahta[0][0] = tahta[1][1];
tahta[1][1] = gecici;
System.out.println("Sol ust kutu: " + kutuGecerli(tahta, 0, 0));
System.out.println("Takas sonrasi gecerli mi: " + gecerliMi(tahta));
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- true true
- true false
- false true
- false false
Not: İkinci şık doğru: `true false`. Takas edilen iki hücre aynı kutuda; kutu hâlâ dokuz farklı rakam içeriyor ve `kutuGecerli` haklı olarak `true` diyor. Ama 5 ile 7 yer değiştirdiği için birinci satırda iki tane 7 var; `gecerliMi` satır denetiminde `false` döndürüyor. "false false" diyenler "tablo bozulduysa her denetçi yakalar" diye düşünüyor; en kalabalık yanlış grup bu olacak. "true true" diyenler kutunun geçerli kalmasından tablonun da geçerli kaldığı sonucunu çıkarıyor; dersin son cümlesi tam onlar için: **Tek bir denetimin geçmesi, her şeyin doğru olduğunu kanıtlamaz.** "false true" diyenler iki metodu karıştırmış. Run'dan sonra üç gruplu etkinliğe geç: satır, sütun ve kutu denetçileri hangi bozulmayı yakalar? Açılış hikayesine ve on birinci haftanın testlerine bağla.

## Hata Avı (zaman kalırsa; 7. deste bittikten sonra, üçüncü satır boş sekmeye yazılıp Run edilmeden önce, 56. dk)

**6. Çoktan seçmeli: Bu iki satır çalıştırılınca ne olur?**
```java
int[][] u = new int[2][];
u[0][0] = 1;
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- Sorunsuz çalışır; hücreye 1 yazılır
- ArrayIndexOutOfBoundsException ile durur
- NullPointerException ile durur
- Program derlenmez
Not: Üçüncü şık doğru: `NullPointerException`. `new int[2][]` yalnızca iki kutuluk dış diziyi oluşturur; satırları oluşturmaz. `u[0]` henüz hiçbir diziyi göstermiyor, yani `null`; olmayan bir satırın kutusuna yazılamaz. İkinci destenin resmini tahtada yeniden çiz: dış dizi var, oklar yok. "ArrayIndexOutOfBoundsException" diyenler doğru yöne bakıyor ama sebebi yanlış koyuyor: Sorun indeksin büyüklüğü değil, satırın yokluğu; on birinci haftanın Tony Hoare hikayesini hatırlat. "Derlenmez" diyenlere: Boş bırakılan ikinci köşeli parantez geçerli bir yazımdır; düzensiz diziler böyle kurulur. "Sorunsuz çalışır" diyenler `new`'un bütün tabloyu oluşturduğunu varsayıyor. Zaman yoksa bu soru atlanır; Hata Avı eve kalır.

## Kapanış (kapanış duyurularından önce, 58. dk)

**7a. Çoktan seçmeli (çoklu seçim): Bugün hangi deste hâlâ bulanık? En fazla iki tane seçin.**
Tür: Multiple Choice · Çoklu seçim (en fazla 2) · Sonuç hemen açık
- 1 Tablo: önce satır, sonra sütun
- 2 Dizilerin dizisi ve düzensiz dizi
- 3 İç içe döngüyle gezmek
- 4 Satır toplamı ve sütun toplamı
- 5 Komşular ve sınır denetimi
- 6 Sudoku denetçisi
- 7 Portfolyoda tablo ve KT4
- Hiçbiri, hepsi net
Not: En çok işaretlenen iki desteyi yüksek sesle söyle. 2. deste yüksek çıkarsa beklenen bir şey: "Kod kutusunu Python Tutor'da adım adım ilerletin; üç ayrı kutu grubunu ve okları kendi gözünüzle görün, sonra resmi bir kez kendiniz çizin." 4. deste yüksek çıkarsa: "İki metodu yan yana yazın ve farklı olan iki yeri işaretleyin; Lab 13'te ikisini de kendiniz yazacaksınız." 5. deste yüksek çıkarsa: "Dört koşulu ezberlemeyin; kareli kağıtta köşedeki bir hücrenin komşularını çizin, koşullar kendiliğinden çıkar." 6. deste yüksek çıkarsa sakinleştir: "Kod uzun ama içinde yeni bir şey yok; üç küçük denetçi ve onları çağıran bir metot." Sonucu lab sorumlu hocasına ilet. 7. deste yüksek çıkarsa 7b'nin cevaplarıyla birlikte oku.

**7b. ★ Açık uçlu (7. destenin içinde, bir dakikalık kağıt çalışmasından hemen sonra, 53. dk): Tek cümleyle: Uygulamanızın çekirdek algoritması nedir ve hangi metodun içinde duruyor?**
Tür: Open-Ended (Text Wall) · Anonim
Not: Bu duvar 14. haftanın üç dil bölümünü belirliyor; aynı gün oku ve kümele. Beklenen kümeler: "toplamı hesaplamak", "en büyüğü ya da en küçüğü bulmak", "bir değeri aramak", "ortalama ve rapor", "indirim ya da kural uygulamak". Algoritma olmayan cevapları ayrıca say: "menü", "program çalışıyor", "kullanıcıdan veri almak", "bilmiyorum". Bu küme büyükse derste yalnızca şunu söyle: "Çekirdek algoritma, uygulamanızın bir girdi alıp bir sonuç ürettiği yerdir; menü onu çağıran kabuktur. Hafta sonu tek bir metodu seçin ve kağıtta küçük bir örnekle izleyin." Metot adı yazamayanların oranı, KT3'te kodunu metotlara bölmemiş olanların kaba bir göstergesidir. 14. haftada Python ve C'ye birlikte çevrilecek örnek, en kalabalık kümeden seçilsin. Sonucun özetini lab sorumlu hocasına ilet; Lab 13'te bitirenler portfolyoya dönecek.

---

### Kurulum ipuçları

- 1., 2., 3., 4., 5. ve 6. sorularda "Show results" kapalı başlasın; önce oy, sonra Run ya da tahtada sayım, sonra sonuç. 7a sonuç açık.
- Bütün kod bloklarını Poll Everywhere'e görsel olarak ekle (metin olarak girilirse girintiler bozulur). 4. sorudaki `tahta` tablosunun dört satırı alt alta, hizalı görünsün.
- 1. soruyu iki dakikalık ikili konuşma **bittikten sonra** aç; bulmacanın açılır cevabı oylama bitene kadar kapalı kalsın.
- 2. soruda mülakat kartının cevabı sayfada açılır kutuda duruyor; oylama bitene kadar açma. `m.length` ve `m[0].length` sorularını sözlü sor, ayrı oylama açma.
- 3. soruyu bir dakikalık sessiz çalışma bittikten sonra aç; ikinci tabloyu (üç satır, iki sütun) oylamadan **sonra** çalıştır.
- 4. soruda kutunun `hint` metni ve çıktı satırları yansıda görünmesin; kodu OnlineGDB sekmesinden göster. `doluMu` kartını sözlü sor.
- 5. soruda kutunun `hint` metni cevabı veriyor; OnlineGDB sekmesinden göster ve Run'a basmadan önce oylamayı aç. Çıktının ilk satırını (`Cozum gecerli mi: true`) önceden ayrı bir çalıştırmayla göstermek istersen takas satırlarını geçici olarak yorum yap.
- 7a'da çoklu seçim açık ve "en fazla 2 seçim" sınırı konmuş olsun; 7b'de küfür filtresini aç. 7b diğer sorulardan önce, 7. destenin içinde açılır; sırayı karıştırma.
- 1. sorunun "7" ve "9", 2. sorunun "ikisi de geçerli" ve "yalnızca m[2][1]", 3. sorunun "21" ve "hata verip durur", 4. sorunun "3" ve "hata verip durur", 5. sorunun "true true" ve "false false", 6. sorunun "ArrayIndexOutOfBoundsException" yüzdelerini iki şube için ayrı kaydet; 2. ve 3. soruların sonuçlarını lab sorumlu hocasına ilet.
- Geçen haftanın Poll 7b kümelerini (KT3'te takılınan yerler) derse girmeden önce bir kağıda yaz; açılış duyurusunda ve 7b'nin sonucunu yorumlarken kullanılacak.
- İnternet yoksa: Şıkları tahtaya yaz, el kaldırt, sayıları senaryo belgesinin kenarına not et; 7b'yi küçük kağıtlara yazdırıp çıkışta topla.
