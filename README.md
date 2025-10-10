# Genel-nternet-Programlama-Sorular-hafta-1-Bölüm 1: Genel İnternet Programlama Soruları
!!Bu sorulara kendim cevap verdim ve bu cevaplari internetten buldugum bilgiler ile destekledim!!

1. İnternetin temel çalışma prensibini kısaca açıklayınız.
 İnternet, cihazlar arasında veri paketleriyle iletişim kuran küresel bir ağdır. Her cihazın bir IP adresi vardır ve veri, TCP/IP protokolleriyle yönlendirilerek doğru hedefe ulaşır.


2. IP adresi ve DNS arasındaki farkı açıklayınız. IP adresi, internete bağlı her cihazın sayısal kimliğidir. Örneğin, bir web sunucusunun IP adresi “142.250.190.78” olabilir.
DNS (Domain Name System) ise bu sayısal adresleri kolay hatırlanabilir alan adlarına çeviren sistemdir. Örneğin, “www.google.com” yazıldığında DNS bu alan adını ilgili IP adresine dönüştürür.


3. TCP ve UDP arasındaki farkları belirtiniz.
TCP ve UDP, internet üzerinden veri iletimi sağlayan iki farklı protokoldür. Aralarındaki temel farklar şunlardır:

🔁 TCP (Transmission Control Protocol)
• 	Bağlantı kurar: Veri iletiminden önce alıcıyla bağlantı kurar (3 yönlü el sıkışma).
• 	Güvenlidir: Paketlerin sırasını ve bütünlüğünü kontrol eder. Veri kaybı olmaz.
• 	Yavaş ama güvenilir: Hata kontrolü ve onay mekanizması nedeniyle daha yavaştır.
• 	Kullanım alanları: Web siteleri (HTTP/HTTPS), e-posta (SMTP), dosya transferi (FTP).

🚀 UDP (User Datagram Protocol)
• 	Bağlantısızdır: Veri doğrudan gönderilir, alıcıyla bağlantı kurulmaz.
• 	Hızlıdır: Hata kontrolü yoktur, bu yüzden daha hızlıdır.
• 	Veri kaybı olabilir: Paketler eksik veya sırasız gelebilir.
• 	Kullanım alanları: Canlı yayınlar, online oyunlar, VoIP (sesli görüşmeler).


4. HTTP protokolü hangi katmanda çalışır ve temel özellikleri nelerdir?
HTTP, internet üzerindeki web sayfalarını tarayıcıya ulaştırmak için kullanılan bir protokoldür ve Uygulama katmanında çalışır. Bu katman, OSI modelinin en üst katmanıdır ve kullanıcıya en yakın olan katmandır.
HTTP, istemci (örneğin tarayıcı) ile sunucu arasında veri alışverişi yapar. Tarayıcı bir web sayfası istediğinde, HTTP protokolü bu isteği sunucuya iletir. Sunucu da HTML, CSS, JavaScript gibi dosyaları HTTP yanıtıyla geri gönderir.
HTTP’nin en önemli özelliklerinden biri durumsuz (stateless) olmasıdır. Yani her istek bağımsızdır; sunucu önceki istekleri hatırlamaz. Bu yüzden oturum takibi için çerezler (cookies) veya oturum yönetimi sistemleri kullanılır.
HTTP, genellikle TCP protokolü üzerinden çalışır. Bu sayede veri güvenli ve sıralı şekilde iletilir. Yeni sürümler olan HTTP/2 ve HTTP/3 ise daha hızlı ve verimli veri aktarımı sağlar.
Kısaca: HTTP, web sayfalarının yüklenmesini sağlayan, uygulama katmanında çalışan, istemci-sunucu arasında metin tabanlı veri alışverişi yapan bir protokoldür.



5. Web tarayıcıları nasıl çalışır? Bir web sayfasını yükleme sürecini adım adım açıklayınız.  
Web Tarayıcıları Nasıl Çalışır? – Adım Adım Açıklama
- Kullanıcı URL girer:
- Tarayıcıya “www.orneksite.com” gibi bir adres yazılır.
- Bu adres aslında bir alan adıdır, ama bilgisayarlar bu adresi tanımaz; IP adresine ihtiyaç duyar.
- DNS sorgusu yapılır:
- Tarayıcı, bu alan adının hangi IP adresine ait olduğunu öğrenmek için DNS sunucusuna sorgu gönderir.
- Örneğin: “www.orneksite.com” → “192.0.2.1”
- Sunucuya HTTP isteği gönderilir:
- IP adresi bulunduğunda, tarayıcı bu adrese bir HTTP isteği yollar.
- Bu istek genellikle “GET” metodudur ve sayfanın içeriğini ister.
- Sunucu yanıt verir:
- Sunucu, istenen sayfanın HTML dosyasını tarayıcıya gönderir.
- Yanıtla birlikte CSS (tasarım), JavaScript (etkileşim) ve görsellerin bağlantıları da gelir.
- Tarayıcı HTML’yi işler:
- Tarayıcı gelen HTML kodunu okur ve sayfanın yapısını oluşturur (DOM ağacı).
- CSS dosyalarıyla sayfa tasarımı uygulanır.
- JavaScript dosyaları çalıştırılır, böylece sayfa etkileşimli hale gelir.
- Sayfa ekranda görüntülenir:
- Tüm dosyalar işlendiğinde tarayıcı sayfayı kullanıcıya gösterir.
- Artık kullanıcı sayfa ile etkileşime geçebilir (tıklama, form doldurma, kaydırma vb.).


6. Frontend ve Backend arasındaki fark nedir? Örneklerle açıklayınız.
Frontend ve Backend, bir web uygulamasının iki farklı tarafıdır. Kısaca:
- Frontend, kullanıcının gördüğü ve etkileşim kurduğu kısımdır.
- Backend, arka planda çalışan, verileri işleyen ve sunucu tarafında gerçekleşen işlemlerdir.

🎨 Frontend Nedir?
- Web sitesinin tasarımı, renkleri, butonlar, metin kutuları gibi görsel öğeleri içerir.
- Tarayıcıda çalışır.
- HTML, CSS ve JavaScript gibi teknolojiler kullanılır.
Örnek:
Bir alışveriş sitesinde ürünleri listeleyen sayfa, sepete ekle butonu, arama kutusu → hepsi frontend’tir.

🧠 Backend Nedir?
- Veritabanı işlemleri, kullanıcı giriş kontrolü, sipariş kaydı gibi işlemleri yapar.
- Sunucuda çalışır.
- Python, PHP, Node.js, Java gibi diller kullanılır.
Örnek:
Kullanıcı sepete ürün eklediğinde bu bilgiyi veritabanına kaydeden sistem → backend’tir.

7. JSON ve XML arasındaki farkları açıklayınız.
JSON daha kısa ve anlaşılır, özellikle web uygulamalarında çok kullanılıyor. XML ise daha detaylı ama yazması ve okuması zor. JSON hızlı çalışır, XML ise daha çok eski sistemlerde tercih edilir.
hatta internetten buldugum  tablo daya iyi analamaniza yardimci olucaktir
### 📊 JSON ve XML Arasındaki Temel Farklar

| Özellik             | JSON (JavaScript Object Notation)           | XML (Extensible Markup Language)             |
|---------------------|---------------------------------------------|----------------------------------------------|
| Yapı                | Anahtar-değer çiftleri                      | Etiket (tag) tabanlı                         |
| Okunabilirlik       | İnsan ve makine tarafından kolay okunur     | Daha karmaşık, uzun                          |
| Veri boyutu         | Daha az yer kaplar                          | Daha fazla yer kaplar                        |
| Hız                 | Daha hızlı ayrıştırılır                     | Daha yavaş                                   |
| Veri türleri        | Sayı, metin, dizi, boolean, nesne           | Metin tabanlı, veri türü tanımı yok          |
| Şema doğrulama      | Doğrudan desteklenmez                       | DTD/XSD ile doğrulama yapılabilir            |
| Yorum desteği       | Yok                                          | Var                                          |
| Güvenlik            | Basit ama enjeksiyonlara açık olabilir      | Daha güvenli yapı sunar                      |
| Kullanım alanı      | Web API, JavaScript, mobil uygulamalar      | Eski sistemler, veri saklama, SOAP servisleri|

---

### 🧪 Örnek Karşılaştırma

**XML:**
```xml
<kisi>
  <isim>Ahmet</isim>
  <yas>30</yas>
</kisi>
```

**JSON:**
```json
{
  "isim": "Ahmet",
  "yas": 30
}
```

---


Kaynaklar:  
[Yücel Alkan – JSON ile XML Arasındaki Farklar](https://www.yucelalkan.com/json-ile-xml-arasindaki-farklar)  
[UltaHost Blog – JSON vs XML Karşılaştırması](https://ultahost.com/blog/tr/xml-ve-json-cok-kapsamli-bir-karsilastirma-ve-avantajlari/)  
[AWS – JSON ve XML Farkları](https://aws.amazon.com/tr/compare/the-difference-between-json-xml/)



8. Restful API nedir? Ne amaçla kullanılır?
RESTful API, uygulamaların birbirinden veri alıp göndermesini sağlayan bir sistemdir. HTTP üzerinden çalışır ve genelde JSON formatında veri döner. Web siteleri ve mobil uygulamalar arasında bağlantı kurmak için kullanılır.
Ne Amaçla Kullanılır?
RESTful API’ler, farklı yazılım sistemlerinin birbirleriyle kolayca iletişim kurmasını sağlar. Kullanım alanları:
- Web ve mobil uygulamalar: Örneğin bir hava durumu uygulaması, REST API ile güncel verileri çekebilir.
- E-ticaret sistemleri: Sipariş takibi, ürün bilgisi, ödeme işlemleri.
- Sosyal medya platformları: Gönderi paylaşımı, kullanıcı bilgisi güncelleme.
- Finans ve bankacılık: Güvenli işlem takibi, bakiye sorgulama.

9. Güvenli internet iletişimi için kullanılan HTTPS protokolünün avantajlarını açıklayınız.
HTTPS, internet üzerindeki veri alışverişini şifreleyerek güvenli hale getirir. Özellikle kişisel bilgiler, şifreler ve ödeme verileri gibi hassas bilgilerin korunmasında büyük avantaj sağlar.Asagidaki tabyoda bir goz at derim.
İşte HTTP ve HTTPS protokollerinin farklarını gösteren kısa ve net bir tablo:

---

### 🔐 HTTP vs HTTPS Karşılaştırma Tablosu

| Özellik              | HTTP                                      | HTTPS                                     |
|----------------------|-------------------------------------------|-------------------------------------------|
| Açılım               | HyperText Transfer Protocol               | HyperText Transfer Protocol Secure        |
| Güvenlik             | Şifreleme yok                             | SSL/TLS ile veri şifrelenir               |
| Veri Bütünlüğü       | Veri değiştirilebilir                     | Veri bozulmadan iletilir                  |
| Kimlik Doğrulama     | Yok                                       | Sertifika ile doğrulama yapılır           |
| Kullanım Alanı       | Basit web siteleri                        | E-ticaret, banka, giriş sayfaları         |
| Tarayıcı Uyarısı     | “Güvenli değil” uyarısı alabilir          | Güvenli simge (🔒) görünür                 |
| SEO Etkisi           | Olumsuz                                   | Google’da daha iyi sıralama sağlar        |


---

10. Çerezler (Cookies) nedir? Web sitelerinde nasıl kullanılır?
Çerezler, web sitelerinin beni tanımasını sağlar. Giriş yaptıysam beni hatırlar, sepetimi korur ve tercih ettiğim dili unutmadan gösterir. Ayrıca reklamları bana göre ayarlamak için de kullanılır





