# Hızlı Ruby

[English](README.md) · **Türkçe**

Kolay ve hızlı öğrenme için kısa Türkçe Ruby ders notları: kurulum, değişkenler, girdi / çıktı, metinler ve sayılar.

> **Durum:** Arşivlendi. 2015 tarihli eğitim notları; kayıt için duruyor, artık geliştirilmiyor.

Bu notları Mart 2015'te Ruby'yi kendim öğrenirken, yeni başlayanlar için hızlı bir Türkçe giriş olsun
diye yazdım. Her derste konu kısa örnekler ve çıktılarıyla anlatılıyor. Seri beşinci derste kalıyor.

## Dersler
1. [Kurulum](01_Kurulum.md) — Windows'ta RubyInstaller, Linux'ta `apt-get`, `ruby -v` ile kontrol
2. [Değişkenler ve Yorum Satırı](02_Deyiskenler_ve_Yorum_Satiri.md) — yorum satırları, adlandırma kuralları, paralel atama, yerel, global, sınıf ve örnek değişkenleri, sabitler, semboller
3. [Temel Girdi ve Çıktı İşlemleri](03_Temel_Girdi_ve_Cikti_Islemleri.md) — `puts`, `print`, `gets`, `inspect`, `chop`, `chomp`
4. [Metinler](04_Metinler.md) — `String.new`, tırnaklar ve `#{}`, `%Q` / `%q`, heredoc, kaçış karakterleri, `length`, `count`, birleştirme, büyük / küçük harf metotları, `strip`, `to_s`, `split` / `join`
5. [Sayılar](05_Sayilar.md) — `Numeric` sınıf hiyerarşisi, `Fixnum` / `Bignum`, sekizlik, ikilik ve onaltılık sayılar, `Float`, `Complex`, `Rational`, `BigDecimal`

> 2015'te Windows'ta Ruby 2.2 için yazıldı. Bazı ayrıntılar eskidi: `Fixnum` ve `Bignum`, Ruby 2.4'te
> `Integer` altında birleşti; `BigDecimal.new` kaldırıldı (`BigDecimal("0.5")` kullan). Metinler
> dersindeki birkaç örnek çıktı da yanlış.

## İlgili projeler
- [rails_starter_kit](https://github.com/furkancelik/rails_starter_kit) — aynı hafta yazdığım Rails scaffold uygulaması
- [Sinatra-MVC](https://github.com/furkancelik/Sinatra-MVC) — aynı ayın sonunda hazırladığım Sinatra MVC iskeleti
