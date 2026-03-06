# Hepsiburada Android Maestro Basic Project

Bu proje, Android için Maestro kullanarak Hepsiburada mobil uygulamasında
guest kullanıcı akışıyla ürün arama, filtreleme, ürün detay açma ve sepete ekleme
senaryosunu test etmek için hazırlanmıştır.

## Amaç
- Uygulamayı aç
- “Adidas ayakkabı” ara
- Filtre uygula
- Ürün detayına git
- Sepete ekle
- Giriş ekranı gelirse guest devam et
- Sepette ürün bilgilerini doğrula

## Klasör Yapısı
- `flows/main` → ana test akışı
- `flows/common` → ortak yardımcı akışlar
- `flows/search` → arama ile ilgili akışlar
- `flows/filter` → filtre akışları
- `flows/product` → ürün detay ve sepete ekleme
- `flows/cart` → sepet doğrulamaları
- `config` → test verileri ve environment