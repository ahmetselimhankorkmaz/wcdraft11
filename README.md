# WCDraft11

2026 Dünya Kupası için tarayıcıda oynanan kadro kurma ve turnuva simülasyonu oyunu. 2026 yazında 300 binden fazla kez oynandı.

**[wcdraft11.com adresinde oyna](https://wcdraft11.com)** · Ücretsiz, indirme yok, Türkçe ve İngilizce

*In short: a browser game where you draft a squad from 48 national teams and simulate the 2026 World Cup. One HTML file, no framework, no build step.*

![Kadro kurma ekranı: çarktan gelen ülke, oyuncu listesi ve saha dizilişi](docs/draft.png)

## Nasıl oynanıyor?

1. 48 ülkeden birini seç. Turnuvada onu temsil edeceksin.
2. Çarkı çevir, gelen ülkeden bir oyuncu al ve sahaya yerleştir. Üç pas hakkın var.
3. On iki turda ilk 11'ini ve bir yedeği tamamla, kaptanını seç.
4. Grup maçlarından finale kadar turnuvayı izle.

Her kıtadan alabileceğin oyuncu sayısı sınırlı, o yüzden yalnızca yıldızları toplayarak kadro kuramıyorsun.

| Kura | Maç |
|---|---|
| ![On iki gruplu kura ekranı](docs/kura.png) | ![Canlı maç anlatımı](docs/mac.png) |

## Maçlar nasıl hesaplanıyor?

Skor rastgele çekilmiyor. Her maçta şu sıra işliyor:

1. **Takım gücü:** Kaleci, savunma, orta saha ve hücum ayrı puanlanıyor. Yanlış mevkideki oyuncu ve dengesiz diziliş gücü düşürüyor.
2. **Gol beklentisi (xG):** Güç farkı, bir takımın hücumunun diğerinin savunmasıyla eşleşmesi, orta saha üstünlüğü ve kaleci birlikte hesaplanıyor.
3. **Skor:** Goller bu beklentiden Poisson dağılımıyla üretiliyor. Denk takımlar arasında 6-0 gibi inandırıcı olmayan sonuçlar törpüleniyor.

Motorun her eşleşme için 20.000 kez çalıştırılmasıyla çıkan sonuçlar:

| Güç | İlk takım kazanır | Beraberlik | Maç başına gol |
|---|---|---|---|
| 80 - 80 | %36 | %28 | 2,2 |
| 84 - 80 | %52 | %26 | 2,3 |
| 90 - 80 | %75 | %24 | 2,2 |

Güçlü takım favori ama sürpriz hâlâ mümkün.

## Teknik

- Tek `index.html`: HTML, CSS ve JavaScript. Framework ve derleme adımı yok.
- 48 ülke, 549 oyuncu, 5 diziliş
- Telefonda sekmeli arayüz
- Klavyeyle oynanabilir oyuncu kartları ve ekran okuyucu duyuruları
- Google Analytics ile oyun içi olay takibi

Kendi bilgisayarında açmak için `index.html` dosyasını tarayıcıda aç. Sunucu gerekmez.

Ürün ve tasarım kararları [PRODUCT.md](PRODUCT.md) ve [DESIGN.md](DESIGN.md) dosyalarında.

## Nasıl geliştirildi?

Oyunun fikrini, kurallarını ve tasarım yönünü ben belirledim. Kodu Claude Code ile geliştirdim.

WCDraft11 bağımsız bir hayran projesidir; FIFA ile bağlantısı yoktur.

**Ahmet Selimhan Korkmaz** · [LinkedIn](https://www.linkedin.com/in/ahmet-selimhan-korkmaz-aa4043417)
