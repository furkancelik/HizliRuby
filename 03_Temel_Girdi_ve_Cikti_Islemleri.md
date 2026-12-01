# 03.Temel Girdi ve Çıktı İşlemleri

## Çıktı İşlemleri Puts ve Print
puts metodu kendisinden sonra gelen metinleri yazar ve hemen arkasından \n (yeni satır karakteri) ekler yani alt satıra geçer.
print metodunun puts metodundan farkı \n karakterini eklememesidir.
Diğer bir farklarından birtaneside puts metodu tampon belleği hemen temizlerken prit metodu bunu yapmaz

## Girdi İşlemleri Gets
Kullanıcıdan bir bilgi girişi beklediğimizde kullanılan metot gets metodudur.

```
print "Adınız: "
ad = gets
print "Merhaba" , ad , "Hoşgeldin!"
```
Çıktı Şöyle Olacaktır;
```
Adınız: Furkan
Merhaba Furkan
Hoşgeldin!
```

bir sorun var gibi ad değişkeninden sonra alt satıra geçti print ifadesinde \n karakteri kullanmadık ve kullanıcıda girmedi aslında bu bir sorun değildir.
Gets metodu kullanıcının girdiği metnin sonuna  \n karakteri ekler bunu Rubynin **inspect** metodunu kullarak görebiliriz.

**Nedir bu inspect metodu?**.

Bu metod herhangibir nesneye ait detayları almamıza yardımcı olur.

```
print ad.inspect		#Furkan\n
```
şeklinde bir çıktı alırız yani yukardada belirttiğimiz gibi gets metodu kullanıcı girdisinden sonra \n karakterini eklemiş. Bundan nasıl mı kurtulacaksınız
**chop**  Keserek.

```
print "Adınız: "
ad = gets.chop
print "Merhaba" , ad , "Hoşgeldin!"
```
 
Şeklinde değiştirdiğimizde ekran çıktısı
 
`Merhaba Furkan Hoşgeldin!` Şeklinde olacaktır.

**chop** , **chomp** Metodlarını İnceleyelim.

```
cogul = "arabalar"
tekil = cogul.chomp "lar"
print tekil
```
Ekran Çıktısı araba olacaktır.
chomp ve chop farkları;
chop metodu metnin en son karakterini siler.
chomp metodu metnin son karakteri \n  veya \r ise siler değilse hiçbir işlem yapmaz 
```
ad = "Furkan"
yeni_ad_1 = ad.chop		#Furka
yeni_ad_2 = ad.chomp	#Furkan
```
Şeklinde olacaktır ekran çıktısı.
