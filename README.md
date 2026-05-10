# 360 Derece Hakikat Araştırma ve Karar Motoru V5.3 — İkili Mod Sistemi

**Yazar:** Manus AI | **Tarih:** 10 Mayıs 2026 | **Sürüm:** 5.3

---

## Epistemolojik Dürüstlük Beyanı

Bu sistem "mutlak doğruya" ulaşmayı iddia etmez. Karl Popper'ın *verisimilitude* (hakikate yakınlık) kavramı ve Charles Sanders Peirce'ın *abduction* (en iyi açıklamaya çıkarım) yöntemi temelinde, **"yanılgıya en dayanıklı geçici senteze"** ulaşmayı hedefler. Hiçbir sonuç nihai değildir; her sonuç yeni kanıtlarla yanlışlanmaya açıktır.

Düşünürler veri noktası değildir. Onlar, veriyi yorumlamak için kullanılan **analitik merceklerdir**. Gerçek veri; müşteri davranışı, finansal kayıt, saha gözlemi, hukuki metin, arşiv belgesi ve maddi bulgudur. Bu motor, analitik mercekleri gerçek veriye uygulayarak sentez kalitesini artırır.

> **Temel İlke:** Karanlığı aydınlatmak, yeni bir karanlık üretmemelidir. Bilmiyoruz demek, yanlış bilmekten daha ahlakidir. Karanlığı aydınlatmak; hakikati, merhameti ve delili aynı anda taşımaktır.

---

## 1. Mimari: İkili Mod ve Triyaj

Kullanıcıların ihtiyaçları iki ana kategoriye ayrılır. Sistem çalıştırılmadan önce şu **Otomatik Triyaj** uygulanır:

> **Triyaj İşaret Fişekleri:**
> 1. Zaman ufku 1 yıldan kısa ise → **MOD A**
> 2. Kaynakların %50'sinden fazlası arşiv veya sözlü tarih ise → **MOD B**
> 3. Çıktı para veya pazar metriği içeriyorsa → **MOD A**
> *(Bunlardan ikisi tutarsa mod otomatik seçilir. Kullanıcı manuel geçiş yapabilir.)*

* **Eylem ise:** MOD A (Karar Motoru) çalışır.
* **Anlam ise:** MOD B (Hakikat Araştırma Protokolü) çalışır.
* **İkisi de ise:** Önce MOD B ile hakikat çıkarılır, sonra MOD A ile karar verilir.

### Modlar Arası Geçiş (Hakikatten Faydaya Geçiş Protokolü)
MOD B'den çıkarılan bir hakikat (örneğin kadim bir teknoloji veya şifa yöntemi) pratik bir faydaya dönüştürülmek istenirse; bu çıktı MOD A'ya **'Yüksek Güvenli Araştırma Çıktısı'** olarak verilir.

> **Bağlam Kaybı Kontrolü (Zorunlu):** MOD B çıktısı MOD A'ya girmeden önce şu 3 soruya onay alınmalıdır:
> 1. Önerme tarihsel/ontolojik kökünden koparılmış mı?
> 2. Sınırları açıkça belirtilmiş mi?
> 3. MOD A'da hangi eksenler bu önermeyi test edecek?
> 
> **Müşterekler Kalkanı (Commons Shield):** MOD B'den gelen ve insanlığın faydasına olan bir hakikat (özellikle yerli/kadim bilgi), MOD A'ya aktarıldığında mülkiyetleştirilemez. *Nagoya Protokolü, CBD (Biyolojik Çeşitlilik Sözleşmesi) ve FAYD (Özgür, Önceden ve Bilgilendirilmiş Rıza) ilkelerine uygunluk zorunludur.*

---

## 2. MOD A: KARAR MOTORU (Pragmatik ve Operasyonel)

Bu mod; girişimler, yatırımlar, kurumsal stratejiler ve bireysel yaşam kararları için kullanılır. Hızlı ve operasyonel kararlar için optimize edilmiştir.

### A.1. Çekirdek Eksenler (Mod A)
1. **Problem Tanımı ve Gerçek İhtiyaç** (Ackoff, Frankl)
2. **Kanıt ve Bilimsel Geçerlilik** (Popper, Pearl)
3. **Bilişsel ve Davranışsal Önyargı** (Kahneman, Gigerenzer)
4. **Kullanıcı / Pazar Doğrulaması** (Girard) + *Metodoloji Araçları: Ries, Blank*
5. **Strateji ve Rekabet** (Sun Tzu, Mintzberg) + *Metodoloji Araçları: Kotter, Schein*
6. **Finans ve Ekonomi** (Keynes, Taleb)
7. **Operasyon ve Uygulama** (Deming, Edmondson) + *Metodoloji Araçları: Drucker, Follett, Barnard*
8. **Teknoloji ve Sistemik Etki** (Meadows, Gebru)
9. **Hukuk ve Regülasyon** (Dworkin, Crenshaw)
10. **Etik, İnsan ve Toplum** (Kant, hooks)

### A.2. Kademeli Veto ve Güven Aralığı (Mod A)
Mod A'da **Güven Aralığı** (% olasılık ve etki büyüklüğü) kullanılır. Güven aralığı 3 referans sınıfına göre kalibre edilir:
* **Sınıf 1:** Kendi verin var (±%10)
* **Sınıf 2:** Sektör verisi var (±%25)
* **Sınıf 3:** Sadece sezgi/tahmin (±%40)

**Kademeli Veto Tetikleme Matrisi:**
* **[Yüksek Etki + Düşük Belirsizlik]:** (Örn: Açık KVKK ihlali, ekolojik sınır aşımı) → Otomatik DUR / Yeniden Tasarla
* **[Düşük Etki + Yüksek Belirsizlik]:** → Kanıt düzeyi tartışması başlat
* **[Orta Etki / Orta Belirsizlik]:** → Pilot uygulama + İzleme zorunlu

### A.3. Çıktı ve Eylem (Mod A)
* **Nihai Karar Tavsiyesi:** Devam / Pilot / Yeniden Tasarla / Durdur
* **Eylem Planı:** Plan A (Güvenli), Plan B (Radikal), Plan C (Üçüncü Yol)
* **Zaman Ufku:** Mikro-Aksiyon (İlk 30 gün tohum adım) + Makro-Aksiyon (100 yıllık katedral düşüncesi)
* **Post-Uygulama Geri Besleme:** 90/180 gün sonra Beklenen vs. Gerçekleşen karşılaştırması.

---

## 3. MOD B: HAKİKAT ARAŞTIRMA PROTOKOLÜ (Tarihsel ve Derin)

Bu mod; insanlık tarihinin gizlenmiş, sansürlenmiş veya unutulmuş alanlarını aydınlatmak için kullanılır.

### B.1. Araştırma Başlatma Formu (Mod B Giriş)
Her araştırma şu formla başlar:
* **Araştırılan mesele:**
* **Neden karanlıkta kaldığına dair ilk hipotez:**
* **Çalışılacak epistemik modlar:**
* **Ana kaynak türleri:**
* **Riskli gruplar / korunması gereken kişiler:**
* **Yayın hedefi:**
* **Araştırmanın insanlık faydası:**
* **Bu araştırmanın kötüye kullanım riski:**

### B.2. Çekirdek Eksenler ve Mercek Eşleştirmesi (Mod B)

| No | Eksen | Önerilen Mercek Paketi |
| -: | :--- | :--- |
| 1 | **Mesele Tanımı ve Ontolojik Konum** | Paket 2 (Ontoloji, Etik ve Varoluş) |
| 2 | **Kaynak Eleştirisi ve Arşiv Yöntemi** | Paket 3 (Arşiv ve Sessizlik Arkeolojisi) |
| 3 | **Kronoloji, Bağlam ve Kök Nedenler** | Paket 4 (Ekonomi, Strateji) |
| 4 | **Bu alan neden karanlıkta kaldı?** (Bastırma, ihmal, dil, travma) | Paket 3 (Dekolonyal, Frankfurt Okulu) |
| 5 | **Bastırılmış Sesler ve Arşiv Sessizliği** | Paket 3 (Arşiv ve Sessizlik Arkeolojisi) |
| 6 | **Karşı Hipotez ve Yanlışlama** | Paket 1 (Popper, Feyerabend) |
| 7 | **Etik, Zarar ve Onarım** | Paket 2 (Etik ve Adalet) |
| 8 | **Spiritüel, İrfani ve Sembolik Boyut** | Paket 6 (İrfani, Hermetik, Arketip) |
| 9 | **Radikal Muhalefet (Zorunlu)** | Paket 6 (Radikal Muhalefet) |
| 10 | **Geçici Sentez ve Yeni Sorular** | (Sentez Protokolü — Peirce, Hegel) |

### B.3. Epistemik Modlar, Üçgenleme ve LLM Sınırları

Her eksen analizi aşağıdaki 4 satıra bölünerek yazılır. **Mod Seçim Esnekliği:** Sadece konu için geçerli modları doldurun. Uygun olmayan satıra `[Bu eksen için uygulanmaz]` yazın.

* **[Ampirik]:** Ölçülebilir, arşivsel olgular.
* **[Fenomenolojik]:** İçsel deneyim, bilinç, anlam.
* **[Hermeneutik]:** Metin, gelenek, yorum katmanları.
* **[Apofatik / Bilinmez]:** `[Buradan sonrası dilin/verinin ötesidir]` yazılır. LLM pozitif tanım yapmaz, *Via Negativa* (ne olmadığını söyleme) veya metafor/koan kullanarak alanı mühürler. Maksimum 7 kelime ile sınırlandırılır veya boş bırakılır.

> **Epistemik Üçgenleme:** En güçlü sinyal, aynı sonuca [Ampirik], [Fenomenolojik] ve [Hermeneutik] modlarının en az ikisinden ulaşılmasıdır.

### B.4. İddia Defteri ve Epistemik İsyan İstisnası

MOD B'nin kalbi **İddia Defteri**'dir.

| İddia | Kanıt | Etiket | Üreten Aktör | Erişim Durumu | Çelişki/Karşıt | Güven Düzeyi | Yayın Durumu |
|---|---|---|---|---|---|---|---|
| ... | ... | P1/P2/O1/O2 | ... | Açık/Kısıtlı | ... | Güçlü/Makul/Zayıf/Bilinmiyor | Yayınla/Hipotez/Beklet |

* **[P1]** Birincil kaynak (Arşiv) / **[P2]** Güvenilir ikincil kaynak (Akademi) / **[O1]** Sözlü tarih / hafıza / **[O2]** Abduktif sentez / hipotez.
* **Bilmiyoruz Protokolü:** P1/P2 yoksa kesin tarihsel hüküm verilmez.
* **Epistemik İsyan İstisnası:** Eğer P1 (Resmi Belge) kayıtlarının kasten yok edildiği veya tutulmadığı sistemsel bir sansür söz konusuysa; arşivdeki boşluğun bizzat kendisi bir kanıt sayılır. Bu vakalarda O1 ve sistemik mantık, resmi arşive ihtiyaç duyulmaksızın yeterli hakikat zemini kabul edilir.

### B.5. Asimetrik Güç, Özgürleşme İstisnası ve Karar Ağacı

Çatışma çözülmez, **Diyalektik Gerilim Matrisi** ile tutulur. Ancak etik pusula şu karar ağacı ile çalışır:

1. **Zarar gören yaşayan bir topluluk var mı?** → Evet ise *Asimetrik Güç Sınırı* çalışır, sahte tarafsızlık/uzlaşma aranmaz.
2. **Zarar tarihsel ve fail kurum hala güçte mi?** → Evet ise *Özgürleşme İstisnası* çalışır (statükonun rahatsızlığı risk sayılmaz, hakikat yayınlanır).
3. **İkisi de hayır ise** → *Sorumlu Yayın İş Akışı* çalışır.

> **Özgürleşme İstisnası Güvenlik Kilidi:** Bu istisna kullanılırsa; (1) Zarar/Fayda orantısı 1 cümleyle yazılmalı, (2) Bağımsız 2 hakem/onay veya açık itiraz penceresi tanımlanmalı, (3) Canlı kişilere delilsiz isnat yapılmamalıdır.

### B.6. Kesinlik Dili Standardı ve Kötüye Kullanım Kontrolü

| Güven Düzeyi | Kullanılacak Dil Formatı |
|:---|:---|
| **Güçlü** | "Kanıtlar güçlü biçimde göstermektedir..." |
| **Makul** | "Mevcut kanıtlar bu yorumu makul kılmaktadır..." |
| **Zayıf** | "Bu yalnızca zayıf bir hipotezdir..." |
| **Bilinmiyor** | "Bu konuda güvenilir hüküm verilemez..." |

> **Kötüye Kullanım Kontrolü:** Bu çıktı nefret propagandasına çevrilebilir mi? Bir topluluğa genelleştirilmiş suçlama üretir mi? Mağdur sesini kullanıp başka bir siyasi amaç mı üretiyor?

### B.7. Çıktı Formatı (Mod B)
* **İddia Defteri:** (8 sütunlu tablo)
* **Yönelim İlkesi:** Bu soruda pusulamız ne olmalı?
* **Somutlaştırma:** Yönelim ilkesini hayata geçirecek en küçük adım nedir?
* **Pratik Deneme / Yayın Biçimi:** (Makale, sergi, atölye)
* **Açık Soru:** Bir sonraki derinleşme kapısı nedir?
* **Belirsizlik Beyanı:** "Bu sentez şu 3 varsayıma dayanır, biri çökerse sentez çöker."
* **Yanlışlanabilirlik:** "Bu sentezi yanlışlayacak en kritik kanıt veya kanıt ağı şudur: ..."

---

## 4. Prompt Şablonları

### Prompt A (Karar Motoru)
```text
Konu: [İş, strateji veya yaşam kararı]
Bu konuyu "V5.3 Karar Motoru (MOD A)" ile analiz et.
1. 10 çekirdek ekseni değerlendir (Güven Aralığı kalibrasyonlu, Kanıt Etiketi).
2. Kademeli Veto Tetikleme Matrisini uygula.
3. İkinci derece etki testi yap (5 yıllık ufuk).
4. Nihai Karar Tavsiyesi ver ve Plan A, B, C üret.
5. Çift Zaman Ufku: Mikro-Aksiyon (30 gün) ve Makro-Aksiyon (100 yıl).
6. Post-Uygulama Geri Besleme pivotlarını (90/180 gün) belirle.
```

### Prompt B (Hakikat Araştırması)
```text
Konu: [Aydınlatılacak tarihsel, toplumsal veya felsefi karanlık alan]
Bu konuyu "V5.3 Hakikat Araştırma Protokolü (MOD B)" ile analiz et.
1. Araştırma Başlatma Formunu doldur.
2. 10 çekirdek ekseni uygula. Her eksen için "Önerilen Mercek Paketi"nden maks 3 mercek seç ve gerekçeni 1 cümleyle yaz.
3. Her ekseni 4 epistemik moda böl. Apofatik sınırda SUSMA kuralını (max 7 kelime/metafor) uygula.
4. İddia Defteri tablosunu (8 sütun) oluştur. Epistemik İsyan İstisnası ve Bilmiyoruz Protokolünü işlet.
5. Asimetrik Güç / Özgürleşme İstisnası karar ağacını uygula (Güvenlik Kilidi ile).
6. Kötüye Kullanım Kontrolünü yap ve Kesinlik Dili Standardını kullan.
7. Çıktı: Yönelim İlkesi + Somutlaştırma + Yayın Biçimi + Açık Soru + Belirsizlik Beyanı + Yanlışlanabilirlik.
```

---

## 5. Referans Kütüphanesi (Mercek Paketleri)

*Kullanıcı Talimatı Gereği: Hiçbir isim çıkarılmamıştır. Tartışmalı isimler "Eleştirel Nesne Modülü"ne taşınmıştır. Analiz sırasında yalnızca konuya uygun mercekler çağrılır.*

**Mercek Seçim Algoritması:** Her eksen için; Ana Mercek (1), Karşı Mercek (1), Radikal Muhalefet (1) seçilir.

### Paket 1: Epistemoloji, Bilim ve Bilişsel
* **Bilim ve Metodoloji:** René Descartes, İbn Sina, Alan Turing, Karl Popper, Thomas Kuhn, Charles Darwin, Paul Feyerabend, Sandra Harding, Richard Feynman, Vine Deloria Jr., Linda Tuhiwai Smith, Judea Pearl, Albert Einstein, Marie Curie.
* **Bilişsel ve Davranışsal:** Daniel Kahneman, Amos Tversky, Herbert Simon, Gerd Gigerenzer, Gary Klein.
* **Bilişsel Güvenlik:** Tristan Harris, Sherry Turkle.

### Paket 2: Ontoloji, Etik ve Varoluş
* **Batı Ontolojisi:** Sokrates, Platon, Jean-Paul Sartre, Simone de Beauvoir, Viktor Frankl, Søren Kierkegaard, Iris Murdoch, Lewis Gordon, Diogenes, Edith Stein, Emmanuel Levinas.
* **İkili Olmayan (Non-dual) Ontolojiler:** Nagarjuna, İbnü'l Arabi, Laozi, Nisargadatta Maharaj, Ramana Maharshi, Dogen Zenji, Huang Po.
* **Afrikana Ontoloji ve Epistemoloji:** John Mbiti, Kwasi Wiredu, Ifi Amadiume.
* **Etik ve Adalet:** Immanuel Kant, Friedrich Nietzsche, İmam Gazali, Hannah Arendt, John Rawls, Amartya Sen, Martha Nussbaum, Bernard Williams, Peter Singer, Carol Gilligan, Simone Weil, Aristoteles.
* **Trajik Bilgelik:** Aiskhylos, Sophokles, Fyodor Dostoyevski, James Baldwin, Franz Kafka, Zeami Motokiyo, Kalidasa, Wole Soyinka.

### Paket 3: Toplum, İktidar ve Arşiv
* **Sistemik ve Sosyolojik:** G.W.F. Hegel, İbn Haldun, Karl Marx, Pierre Bourdieu, Max Weber, Niklas Luhmann, Manuel Castells, James C. Scott, Michel Foucault.
* **Eleştirel Tarihçilik:** Quentin Skinner, Eric Hobsbawm.
* **Dil, Söylem ve Hikaye:** Hans-Georg Gadamer, Ludwig Wittgenstein, Roland Barthes, Edward Said, Noam Chomsky, Judith Butler, Walter Fisher, Robert McKee, Hayden White.
* **Dekolonyal ve Eleştirel Sesler:** Frantz Fanon, Walter Mignolo, bell hooks, Audre Lorde, Enrique Dussel, Gayatri Spivak, Boaventura de Sousa Santos, Walter Rodney, Angela Davis, Sylvia Wynter, Achille Mbembe, Aimé Césaire, Howard Zinn.
* **Doğu Klasik Düşünce:** Konfüçyüs, Farabi, İbn Rüşd.
* **Arşiv ve Sessizlik Arkeolojisi:** Michel-Rolph Trouillot, Ann Stoler, Saidiya Hartman.
* **Dijital Arşiv ve Bellek:** Viktor Mayer-Schönberger, Wendy Hui Kyong Chun.
* **Frankfurt Okulu:** Theodor Adorno, Max Horkheimer, Herbert Marcuse, Jürgen Habermas.

### Paket 4: Ekonomi, Strateji ve Operasyon
* **Ekonomi ve Makro-Sistemler:** Adam Smith, John Maynard Keynes, F.A. Hayek, Joseph Schumpeter, Thomas Piketty, Mariana Mazzucato, N.N. Taleb, Hyman Minsky.
* **Strateji ve Oyun Teorisi:** Sun Tzu, Machiavelli, Carl von Clausewitz, John Boyd, Henry Mintzberg, Rita McGrath, John Nash, Thomas Schelling, Robert Axelrod.
* **Mimetik Kuram ve Tüketim Psikolojisi:** René Girard.
* **Operasyon, Pazar ve Değişim (Araçsal Metodolojiler):** W. Edwards Deming, John Kotter, Amy Edmondson, Eric Ries, Steve Blank, Russell Ackoff, Peter Drucker, Chester Barnard, Mary Parker Follett, Edgar Schein.

### Paket 5: Teknoloji, Ekoloji ve Gelecek
* **Teknoloji, Karmaşıklık ve AI:** Ivan Illich, Jaron Lanier, Audrey Tang, Stuart Russell, Timnit Gebru, Ruha Benjamin, Safiya Noble, Evgeny Morozov, Cathy O'Neil, Dave Snowden, Ilya Prigogine, Stuart Kauffman, Edward Lorenz, Melanie Mitchell, W. Brian Arthur, Kate Crawford. *(Not: Mustafa Suleyman ve Nita Farahany çıkar çatışması bağlamında dikkatle kullanılmalıdır.)*
* **Algoritmik Karanlık ve Biyo-Tarih:** Virginia Eubanks, Simone Browne, Harriet Washington, Susan Reverby.
* **Ekoloji, Gezegen ve Derin Zaman:** James Lovelock, Vandana Shiva, Rachel Carson, Bruno Latour, Arne Næss, Robin Wall Kimmerer, Aldo Leopold, Kate Raworth, Murray Bookchin, Jason W. Moore, Johan Rockström, Dipesh Chakrabarty, Timothy Morton.
* **Gelecek ve Uzun Vade:** Roman Krznaric, Toby Ord, Rosi Braidotti, Daniel Schmachtenberger, Nate Hagens. *(Not: Nick Bostrom spekülatif ağırlığı nedeniyle dikkatle kullanılmalıdır.)*

### Paket 6: Hukuk, Beden ve İrfan
* **Hukuk ve Regülasyon:** Ronald Dworkin, Elinor Ostrom, Lawrence Lessig, Helen Nissenbaum, Cass Sunstein, H.L.A. Hart, Kimberlé Crenshaw, Roberto Unger.
* **Beden, Duygu ve Pedagoji:** Maurice Merleau-Ponty, Lisa Feldman Barrett, Rosemarie Garland-Thomson, Antonio Damasio, Paulo Freire, Lev Vygotsky, Maria Montessori, Etienne Wenger, John Dewey.
* **İrfani Gelenek:** Mevlana Celaleddin Rumi, Şems-i Tebrizi, Gautama Buddha, Yunus Emre, Abdülkadir Geylani, Şah-ı Nakşibendi, Thich Nhat Hanh, Sri Aurobindo, Meister Eckhart, Hacı Bektaş Veli.
* **Hermetik ve Apofatik Gelenek:** Hermetik Gelenek (Corpus Hermeticum, Marsilio Ficino), Apofatik Gelenek (Pseudo-Dionysius, Gregory of Nyssa), Şihabeddin Sühreverdi, Moses de León.
* **Arketip ve İmgelem:** James Hillman, Gaston Bachelard, Henry Corbin, Marija Gimbutas, Marcel Detienne.
* **Estetik ve İlham:** Leonardo da Vinci, Rainer Maria Rilke, Walter Benjamin, Susan Sontag, Brian Eno.
* **Radikal Muhalefet (Kendi Yöntemini Sorgulayanlar):** Max Stirner, E.M. Cioran.

---

## 6. Eleştirel İnceleme Nesneleri ve Yapısal Tahribat Vakaları

Bu modüldeki isimler **analitik mercek (epistemik otorite) DEĞİLDİR.** Kendi dönemlerinin karanlığının taşıyıcıları veya yapısal tahribat aktörleri olarak sadece **inceleme nesnesi** olarak kullanılırlar. 
*(Not: Bu kategoriler analitik kolaylık içindir, ontolojik ayrım değildir. Bireysel aktörler yapıları, yapılar bireysel aktörleri üretir.)*

### Bireysel İdeolojik/Politik Tahribat Vakaları
* **Martin Heidegger:** Nazi Ontolojisi ve Eleştirel Okuma
* **Mircea Eliade:** Faşist bağlantılar ve dinler tarihi
* **Carl Jung:** Arketip teorisinin ırkçı kullanımı
* **Joseph Campbell:** Monomit evrenselliği ve oryantalizm
* **René Guénon:** Gelenekçi Okul'un dışlayıcı tonları
* **G.I. Gurdjieff:** Otoriterlik ve istismar iddiaları
* **O.W. Holmes Jr.:** Hukukun Karanlık Yüzü (Eugenics ve zorla kısırlaştırma)
* **Henry Ford:** Antisemit propaganda ("The International Jew")
* **Thomas Midgley Jr.:** Biyosfer Tahribatı (Kurşunlu benzin ve CFC icadı)

### Güç, Tekel ve Veri Kolonyalizmi Vakaları
* **Bireysel Aktörler:** Elon Musk, Jeff Bezos, Bill Gates, Larry Page, Sergey Brin, Mark Zuckerberg, Warren Buffett, Sam Walton, Amancio Ortega, Larry Ellison, Jensen Huang, Li Ka-shing, Michael Porter, Clayton Christensen, Charlie Munger.
* **Yapısal Vakalar:** Doğu Hindistan Şirketi (kolonyalizm + şirket-devlet hibriti), IBM ve Holokost (teknoloji + bürokratik soykırım), Standard Oil / Rockefeller (tekelleşme + regülasyon tarihi), Endüstriyel Tohum Tekelleri / Monsanto-Bayer (biyokorsanlık ve tarımsal tekel).
