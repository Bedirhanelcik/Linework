<p align="center">
  <img src="favicon.svg" width="110" alt="Lino, Linework'ün sarı boya damlası maskotu">
</p>

<h1 align="center">Linework</h1>

<p align="center"><b>Yerinde durmayan çizgiler için bir karakter vitrini.</b></p>

<p align="center">
  <a href="SITE_LINKI">Canlı site</a> ·
  <a href="https://www.linkedin.com/in/bedirhanelcik/">LinkedIn</a>
</p>

![Linework açılış ekranı](docs/hero.png)

## Bu proje ne?

Linework, çizgi film karakterlerini sergileyen tek sayfalık, etkileşimli bir site. Alışılmış portfolyo kalıplarının dışına çıkan, farklı bir çalışma yapmak istedim: sayfa bir şablon gibi değil, canlanmış bir risograf posteri gibi davranıyor.

Ultramarin mavi, güneş sarısı ve pembe; kalın siyah konturlar, iri harfler ve sürekli hafifçe titreyen çizgiler. Kaydırdıkça karakterler çiziliyor, boyalar akıyor, bölümler birbirinin içine dökülüyor.

**Sitenin tasarımı ve içindeki tüm karakter tasarımları bana, Bedirhan Elçik'e aittir.**

## Neler var?

- **Lino:** Açılışta karşılayan sarı boya damlası. Gözleriyle fareyi takip eder, tıklayınca zıplar.
- **Haftanın seçkisi:** Karakterler kaydırdıkça önce mavi kalemle çizilir, sonra mürekkeplenir ve renklenir.
- **Tricks:** Yana kayan bölümde animasyon ilkeleri birer oyuna dönüşür: zıplayan top, kolları çekilebilen karakter, boyanabilen çiçek.
- **Draw:** Çizdiğin çizgiler elle çizilmiş animasyon gibi titrer.
- **Reel:** Siyah mürekkep ekranı kaplar ve tüm kadro bir film şeridinde akar.
- **Submit:** Ziyaretçiler kendi karakterlerini görseliyle birlikte gönderebilir.

![Linework footer](docs/footer.png)

## Nasıl yapıldı?

Framework ve derleme adımı yok; her şey tek bir `index.html` içinde.

| Teknoloji | Kullanım |
| --- | --- |
| HTML, CSS, JavaScript | Yapı, tasarım, oyunlar ve çizim alanı |
| SVG | Karakterler, ikonlar ve titreyen çizgi filtresi |
| three.js ve GLSL | Görsellerdeki WebGL bozulma efekti |
| GSAP ve ScrollTrigger | Kaydırmaya bağlı animasyonlar |
| Lenis | Yumuşak kaydırma |
| FormSubmit | Form gönderimlerini e-postaya iletme |

Fontlar: Dela Gothic One ve Familjen Grotesk. Hareket azaltma tercihi (`prefers-reduced-motion`) desteklenir.

## Yerelde çalıştırma

`index.html` dosyasını tarayıcıda aç. Gönderim formunu denemek için sayfayı bir sunucudan açman gerekir:

```
npx serve
```

Kütüphaneler ve fontlar CDN'den geldiği için internet bağlantısı gerekir.

## Haklar

© 2026 Bedirhan Elçik. Tüm hakları saklıdır. Tasarımlar ve karakterler izinsiz kullanılamaz.
