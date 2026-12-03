# Hafta 11 · Poll Everywhere soru seti (4 Aralık; diziler I)

Öğretim üyesi notu (siteye girmez). Ders 60 dakikalık shot akışıyla, yedi desteyle işleniyor (`docs/hafta-11-ders-senaryosu.md`); sorular akışa göre yerleşti: bulmaca → 2. deste (bir adım fazla) → 3. deste (for-each tuzağı) → 4. deste (referans) → 5. deste (metoda dizi vermek) → kapanış. Toplam 6 soru (kapanış iki parçalı); ★ işaretliler en etkilileri. Her iki şubede aynı set; sonuçları ayrı kaydet. Bütün çıktılar `content/weeks/hafta-11.mdx` içindeki kodlarla aynıdır.

---

## Bulmaca (beş notlu program yansıtıldıktan sonra, Run'dan önce, 3. dk)

**1. Çoktan seçmeli: Program `Ortalamanin ustunde:` yazısının yanına hangi sayıyı yazar?**
```java
int not1 = 72;
int not2 = 45;
int not3 = 88;
int not4 = 60;
int not5 = 95;

double ortalama = (not1 + not2 + not3 + not4 + not5) / 5.0;

int ustunde = 0;
if (not1 > ortalama) { ustunde++; }
if (not2 > ortalama) { ustunde++; }
if (not3 > ortalama) { ustunde++; }
if (not4 > ortalama) { ustunde++; }
if (not5 > ortalama) { ustunde++; }

System.out.println("Ortalama: " + ortalama);
System.out.println("Ortalamanin ustunde: " + ustunde);
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- 1
- 2
- 3
- 5
Not: İkinci şık doğru: Çıktı `Ortalama: 72.0` ve `Ortalamanin ustunde: 2` (88 ve 95). Bu bir ısınma sorusu; asıl iş Run'dan sonraki iki dakikalık konuşmada. "3" diyenler 72'yi de sayıyor: Notlardan biri tam ortalamaya eşit ve koşul `>`, `>=` değil. Bunu söyle ve geç; aynı ayrıntı Lab 11'de karşılarına çıkacak. "1" ya da "5" diyenler toplamı ya da ortalamayı yanlış hesaplıyor; tahtada 72 + 45 + 88 + 60 + 95 = 360 ve 360 / 5.0 = 72.0 yaz. Sonuç ekrandayken asıl soruya geç: "140 kişi için kaç satır? Notları saklamadan bu soru neden cevaplanamıyor?"

## 2. deste, bir adım fazla (yalnızca hata mesajıyla yapılan etkinlikten sonra, "Bir adım fazla" kutusu yansıtılmış ama Run edilmeden önce, 17. dk)

**2. ★ Çoktan seçmeli: Bu program çalıştırılınca ne olur?**
```java
int[] notlar = {72, 45, 88, 60, 95};

for (int i = 0; i <= notlar.length; i++) {
    System.out.println(i + ". kutu: " + notlar[i]);
}
System.out.println("Bitti");
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- Beş notu yazar, sonra Bitti yazar
- Beş notu yazar, sonra hata verip durur; Bitti yazılmaz
- Beş notu yazar, altıncı satırda 0 yazar, sonra Bitti yazar
- Derlenmez
Not: İkinci şık doğru. Program beş satır yazar, altıncı turda `ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5` ile çöker ve `Bitti` hiç yazılmaz. "Altıncı satırda 0 yazar" diyenler 1. destenin bilgisini fazla genelliyor: Boş kutular 0 ile dolar, ama `notlar[5]` boş bir kutu değil, **olmayan** bir kutu. Bu grup büyükse tahtadaki beş kutuya dön ve altıncıyı çizmeye çalış: "Burada kutu yok." Heartbleed'e bağla: C'de bu satır komşu bellekte ne varsa onu yazardı; Java durduruyor. "Beş notu yazar, sonra Bitti" diyenler `<=` işaretini görmemiş; koşulu `i = 5` için sesli sına. "Derlenmez" diyenler makul düşünüyor ama derleyici indeksin değerini bilemez; hata ancak çalışırken ortaya çıkar. Mesajdaki iki sayının aynı olduğunu göster: "İndeks boya eşitse `<` yerine `<=` yazmışsınızdır."

## 3. deste, for-each tuzağı (mülakat kartının kodu boş sekmeye yapıştırılıp bir dakikalık sessiz çalışma bittikten sonra, Run'dan önce, 26. dk)

**3. ★ Çoktan seçmeli: Bir stajyer bütün fiyatları iki katına çıkarmak için bu kodu yazmış. Ekrana ne yazar?**
```java
int[] fiyat = {10, 20, 30};

for (int f : fiyat) {
    f = f * 2;
}

System.out.println(fiyat[0] + " " + fiyat[1] + " " + fiyat[2]);
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- 20 40 60
- 10 20 30
- 60 60 60
- Derleme hatası
Not: İkinci şık doğru: `10 20 30`; hiçbir fiyat değişmez. "20 40 60" diyenler `f`'yi dizinin kutusu sanıyor; dersin hedef grubu bu. Geçen haftanın cümlesini sınıfa söylet: "Kopya gider, asıl kalır." Her turda `f` adında yeni bir kutu açılıyor ve sıradaki elemanın değeri ona kopyalanıyor. Ardından düzeltilmiş sürümü çalıştır (`fiyat[i] = fiyat[i] * 2;`) ve `20 40 60` yazdığını göster. "60 60 60" diyenler `f`'nin turdan tura değer taşıdığını düşünüyor; `f`'nin her turda yeniden kopyalandığını söyle. "Derleme hatası" diyenler for-each değişkenine atama yapılamayacağını sanıyor; yapılır, yalnızca işe yaramaz. Bu yüzdeyi kaydet; Poll 5 ile birlikte okunacak: Bu soruda "kopya" diyen sınıf, 5. destede "kopya ise dizi de değişmez" demeye yatkın olur.

## 4. deste, referans (ipli etkinlikten sonra, "İki ad, tek dizi" kutusunun ilk satırı `a[0]: 99` görüldükten sonra, karşılaştırma satırlarından önce, 33. dk)

**4. Çoktan seçmeli: `System.out.println(a == c);` satırı ekrana ne yazar?**
```java
int[] a = {3, 7};
int[] b = a;

b[0] = 99;

int[] c = {99, 7};
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce oyla, sonra Run)
- true
- false
- Derleme hatası
- Çalışırken hata verir
Not: İkinci şık doğru: `false`. `==` dizilerde içeriği değil **adresleri** karşılaştırır; `a` ve `c`'nin içerikleri kutusu kutusuna aynı (99 ve 7) ama bellekte iki ayrı dizi. "true" diyenler on haftadır `int` değerlerini `==` ile karşılaştırmanın alışkanlığıyla cevap veriyor; tahtadaki ipli resme dön: `a`'nın ipi bir diziye, `c`'ninki tahtanın öbür ucundaki diziye gidiyor. Hemen ardından kutunun geri kalanını çalıştır: `a == b: true` (aynı ip), `a == c: false`, `Arrays.equals(a, c): true`. "İçerik için hazır metot var; kendiniz yazmak isterseniz mülakat kartındaki `ayniMi`." "Derleme hatası" ya da "çalışırken hata" diyenlere: İki diziyi `==` ile karşılaştırmak yasak değil, yalnızca çoğu zaman sormak istediğiniz soru değil.

## 5. deste, metoda dizi vermek ("Çalışan takas" kutusu çalıştırıldıktan sonra, mülakat kartının kodu boş sekmeye yapıştırılıp 90 saniyelik kağıt çalışması bittikten sonra, Run'dan önce, 43. dk)

**5. ★ Çoktan seçmeli: Java pass by value ise bu program ne yazar?**
```java
static void degistir(int[] d) {
    d[0] = 99;
}

static void yenile(int[] d) {
    d = new int[2];
    d[0] = 55;
}

public static void main(String[] args) {
    int[] sayilar = {3, 7};
    degistir(sayilar);
    yenile(sayilar);
    System.out.println(sayilar[0] + " " + sayilar[1]);
}
```
Tür: Multiple Choice · Tek seçim · Doğru cevabı gösterme (önce kağıtta çiz, sonra oyla, sonra Run)
- 3 7
- 99 7
- 55 7
- 55 0
Not: İkinci şık doğru: `99 7`. `degistir` kopya adresi **kullanarak** diziye gider ve ilk kutuya 99 yazar; `yenile` kopya adresin **kendisini** değiştirir, 55'i yeni diziye yazar ve `main`'in değişkeni eski diziyi göstermeye devam eder. Dört şık dört ayrı zihin modelini gösteriyor; yüzdeleri tek tek oku. "3 7" diyenler geçen haftanın kuralını fazla genelliyor: "Kopya gider, o halde metot hiçbir şeyi değiştiremez." Kopyalanan şeyin adres olduğunu ipli etkinlikle bir kez daha göster. "55 7" diyenler tam ters uçta: "Diziler pass by reference geçer, metot ne yaparsa bana yansır." Kürsüde göster: `yenile`'yi tutan gönüllü ipini bırakıp yeni bir diziye bağlanır; `main`'in ipi yerinden oynamaz. "55 0" diyenler aynı modelle bir adım daha ileri gidiyor; yeni dizinin `main`'e hiç ulaşmadığını söyle. Doğru cümleyi tahtaya yaz ve sınıfa tekrarlat: **Metot diziyi değiştirebilir, ama çağıranın değişkenine başka bir dizi gösteremez.** "3 7" yüzdesini geçen haftanın Poll 2 "7 3" yüzdesiyle yan yana kaydet.

## Kapanış (7. deste bittikten sonra, kapanış duyurularından önce, 56. dk)

**6a. Çoktan seçmeli (çoklu seçim): Bugün hangi deste hâlâ bulanık? En fazla iki tane seçin.**
Tür: Multiple Choice · Çoklu seçim (en fazla 2) · Sonuç hemen açık
- 1 Dizi oluşturmak: yüz kutu, tek ad
- 2 İndeks ve sınır: son kutu length eksi bir
- 3 Diziyi gezmek: for ve for-each
- 4 Dizi değişkeni adres tutar
- 5 Metoda dizi vermek: kopyalanan adres
- 6 Sayaç dizisi
- 7 Portfolyoda işlem kaydı
- Hiçbiri, hepsi net
Not: En çok işaretlenen iki desteyi yüksek sesle söyle. 4. ya da 5. deste yüksek çıkarsa beklenen bir şey: "Lab 11 kağıtta izlemeyle başlıyor; kutuları ve okları kendi elinizle çizeceksiniz. Kağıt kalem getirin." Sonucu lab sorumlu hocasına ilet. 6. deste yüksek çıkarsa ve derste kısaltıldıysa: "Sayaç dizisini Lab 11'in son görevinde yazacaksınız; önce sayfadaki zar kutusunu üç kez çalıştırın." 7. deste yüksek çıkarsa sakinleştir: "Bu hafta yalnızca iki satır: diziye kaydet, sayacı artır. Rapor metotları gelecek hafta." 2. ya da 3. deste yüksek çıkarsa 12. haftanın açılışında bir dizi gezme sorusuyla başla.

**6b. ★ Açık uçlu: Bu hafta sayfa değişti; kapsüller kare kare ilerleyen destelere döndü. Tek cümleyle: Bu düzen işinize yaradı mı, neyi değiştirirdiniz?**
Tür: Open-Ended (Text Wall) · Anonim
Not: Bu duvar 12. haftanın biçimini belirliyor; aynı gün oku ve üç kümeye ayır. "Devam": hangi kareyi sevdiklerini not et (büyük olasılıkla Sahadan). "Eski düzen": Gerekçeye bak; "bütünü göremiyorum" diyorlarsa Düz oku düğmesini kapanışta bir kez daha göster, çünkü büyük olasılıkla fark etmediler. "Karışık": En sık geçen somut öneriyi yaz (kare sayısı, sıra, telefonda kaydırma). Derste yalnızca şunu söyle: "Hepsini okuyacağım; gelecek haftanın sayfası bu cevaplara göre şekillenecek." Tartışmaya girme. Tartışma sorularının beşincisi aynı konuyu soruyor; isteyen orada uzun yazabilir.

---

### Kurulum ipuçları

- 1., 2., 3., 4. ve 5. sorularda "Show results" kapalı başlasın; önce oy, sonra Run, sonra sonuç. 6a sonuç açık.
- Bütün kod bloklarını Poll Everywhere'e görsel olarak ekle (metin olarak girilirse girintiler bozulur).
- 2. soruyu, yalnızca hata mesajıyla yapılan etkinlikten **sonra** aç; sınıf mesajı görmüş olacak ama kodu ilk kez görecek. Mesaj soruyla aynı anda yansıda kalmasın.
- 3. ve 5. soruları, kağıt çalışması için verilen süre **bittikten sonra** aç; soru açıkken kağıtta çalışmasınlar, cevaplarını işaretlesinler.
- 4. soruyu "İki ad, tek dizi" kutusunun ilk çıktı satırı görüldükten sonra aç; karşılaştırma satırlarını oylama bitene kadar geçici olarak yoruma al.
- 6a'da çoklu seçim açık ve "en fazla 2 seçim" sınırı konmuş olsun; 6b'de küfür filtresini aç.
- 1. sorunun "3", 2. sorunun "altıncı satırda 0", 3. sorunun "20 40 60", 4. sorunun "true", 5. sorunun "3 7" ve "55 7" yüzdelerini iki şube için ayrı kaydet; 3. ve 5. soruların sonuçlarını lab sorumlu hocasına ilet.
- Geçen haftanın Poll 2 sonucunu ("7 3" yüzdesi) derse girmeden önce her iki şube için ayrı ayrı bir kağıda yaz; 5. desteyi açarken ve 5. sorunun sonucunu yorumlarken kullanılacak.
- İnternet yoksa: Şıkları tahtaya yaz, el kaldırt, sayıları senaryo belgesinin kenarına not et; 6b'yi küçük kağıtlara yazdırıp çıkışta topla.
