# Phishing Avcısı

Şüpheli bir linki ya da gelen SMS'in, e-postanın tamamını yapıştır. Araç linkin gerçekte hangi siteye gittiğini ve hangi hileleri kullandığını gösterir.

### ▶ [Tarayıcıda aç](https://hqpe.github.io/ai-projects-phishing-avcisi/)

Her şey tarayıcında çalışır: hiçbir şey internete gönderilmez, link açılmaz. Kurulum yok; istersen `index.html` dosyasını indirip çift tıklayarak da açabilirsin.

![Örnek: sahte kargo SMS'i](docs/ornek.png)

## Neye bakıyor

- **Asıl site:** Adresi parçalarına ayırıp gidilen siteyi büyük harflerle gösterir; alt alanları ve yolu "süs" olarak işaretler.
- **Marka taklidi:** `paypal.com.hesap-dogrulama.top`, `garantibbva.com.tr-mobil-giris.com`, `ptt-kargo-teslimat.xyz` gibi bankaları, e-Devlet'i, kargo şirketlerini ve büyük siteleri taklit eden adresler.
- **Harf oyunları:** `paypa1`, `steamcommunlty` gibi bir iki harfi değiştirilmiş adresler.
- **Başka alfabeden harfler:** Latin harfi gibi görünen Kiril ya da Yunan harfleriyle yazılmış adresler (`xn--` ile başlayanlar), Türkçe karakterle taklit (`zıraatbank`).
- **@ hilesi, çıplak ya da gizlenmiş IP adresi, alışılmadık kapı numarası.**
- **Kısaltılmış linkler, ücretsiz site platformları, oltalamada çok kullanılan uzantılar** (.xyz, .top, .zip…).
- **Yönlendirme:** Link içinde saklanan ikinci adres de ayrıca incelenir.
- **Mesajdaki ipuçları:** Acele ettirme, korkutma, ödül vaadi, kargo bahanesi, şifre ya da kod isteme.

`hxxp://ornek[.]com` gibi zararsızlaştırılmış linkler de okunur.

## Sınırlar

Araç sadece adresin yazılışına bakar, sitenin içeriğini açmaz. Temiz görünen bir link de zararlı olabilir. Emin değilsen linke tıklama; kurumun uygulamasını aç ya da adresi kendin yaz.
