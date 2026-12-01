# 02.Değişkenler ve Yorum Satırı

### Yorum Satırı

Yorum Satırı Oluşturabilmek İçin Diez (#) karakteri kullanılır.

```
# bu tek satırlık bi yorum satırıdır
```

Çok Satırlık  yorumlar için 

```
=begin
çok 
satırlı
yorumlar
=end
```

Şeklinde Kullanılır.

### Değişkenler

Değişken isimleri küçük yada büyük harf , alt tire (_),$,@,@@ karakterlerinden birisiyle başlamak zorundadır.

##### Değişken Örnekleri
```
Geçerli İsimlendirme                  Geçersiz İsimlendirme
toplam			#Yerel Değişken            	-sayi
kULLANici_Adi	#Yerel Değişken				sen&ben
_Yakit_Tipi		#Yerel Değişken				veri#Tipi
$altif_no		#Global Değişken			2_B_OR_Not_2_b
@adres_bilgisi	#Örnek Değişkeni			@gmail.com
@@sinif_adi		#Sınıf Değişkeni			@@cok iyi
PI_SAYISI		#Sabit						AVAGADRO_SABITI*
```
##### Değişkenlere Değer Atamak

Genellikle ` = ` kullanılır.

Rubi'nin özelliklerinden birtanesi **Paralel Değişken Atama**dır.

```
a,b,c = 1,2,3
# a = 1 oldu
# b = 2 oldu
# c = 3 oldu
```
İki değişkenin değerini birbiriyle değiştirmek zorunda kaldığımız durumlarda başka bir programlama diliyle yapılmaya kalksak geçici bir değişken 
ouşturmamız gerekecek ona bir değeri eklememiz gerekecekti şu şekilde;

```
gecici = a
a = b
b = gecici
```
şeklinde a'nın değeri ile b'nin değerlerini değiştirmiş olduk ama bunu Ruby'de paralel atamayı kullanarak;

```
a,b = b,a
```

Şeklinde Yapabiliriz.

#### Değişken Türleri
##### Yerel Değişkenler
Yerel Değişkenler sadece tanımlandıkları blok içerisinde kullanılabilirler. Mesela bir döngü içinde tanımlanan bir yerel değişken döngü dışında erişilemez.
**Yerel Değişkenler Küçük Harf ya da Alt Tire (_) Karakteriyle Başlamak Zorundadır.**

```
sayac = 0
_sayac = 4
ornek_degisken = "Örnek"
```

**Yerel Değişkenleri Tanımladığımız Anda İlk Değerini Vermek Zorundayız Aksi Taktirde Yorumlayıcı Bu Tanımlamalara Bir Değişken Tanımlaması Yerine Metod Çağrısı Olarak Algılar ve undefined method (tanımlanmamış metod) hatası verir.

		
##### Global Değişkenler

Global değişkenler yerel değişkenlerin aksine nerede tanımlandıklarına bakılmaksızın tüm program boyunca kullanılabilirler.
Global değişkenler tanımlanırken isminin başında ` $ ` (dolar) işareti bulunmalıdır.
Global değişkenin tanımlandığı anda ilk değerinin verilmemesi durumunda yorumlayıcı bunu **nill** (boş) olarak değerlendirir. Dolayısıyla ilk değer vermek zorunlu değildir.

##### Sınıf Değişkeni
Sınıf değişkeninin isminin başında iki adet ` @ ` karakteri bulunur ve bu sınıfın tüm örnek nesneleri tarafından kullanılabilirdir.
**Yerel değişkenler gibi oluşturuldukları anda ilk değeri verilmelidir.**

```
@@toplam  = 0
```

##### Örnek Değişkenleri
Sınıf değişkenlerine benzer ancak bu değişkenler o sınıftan türemiş olan geçerli örnek tarafından erişibilirdirler. İsimlerinin başında ` @ ` karakteri bulunur.
**Yorumlayıcı ilk değer verilmesi konusunda Global değişkenlere davrandığı gibi davranır yani nill olarak algılanır**

```
@isim  = "Furkan"		
```

##### Sabitler
Program boyunca değerinin değişmeyeceğini düşündüğümüz değişkenleri sabit olarak adlandırabiliriz. Sabit isimleri büyük harfle başlamak zorundadırlar. Genellikle tümü büyük harfle yazılır.

```
KDV_ORANI = 0.18
KARBOM_ATOM_NO = 6
```

##### Semboller
Diğer dillerde olmayan semboller Ruby'e özeldir.
Semboller metinlere çok benzerler. Aralarındaki en büyük fark;
Metinler her oluşturulduğunda içeriği aynıda olsa bellekte yeni bir String nesnesi oluşturulur ama semboller bellekte sadece bir kez oluşturulurlar ve tüm oturum boyunca burada sabittirler.
Ruby de her nesnenin bir kimliği vardır bu kimlik bilgisine ` object_id ` metodu ile erişiriz.

```
puts "Metin".object_id	#23432596
puts "Metin".object_id	#23223846
```
Görüldüğü gibi aynı karakterleri içerdikleri halde her metin için yeni bir nesne oluşturulur. Şimdi aynı örneği semboller için yapalım.
**Semboller : (iki nokta üst üste) karakteriyle başlarlar. (bazı durumlar hariç).**

```
puts :metin.object_id		#548932
puts :metin.object_id		#548932
```

Şeklinde sonuç almış olduk.
	

##### Kısaca Değişkenler

| **İlk Karakterler**	| **Değişken Türü** |
| --------------------- |:-----------------:|
| a-z veya alt tire (_) | Yerel Değişken    |
| $         			| Global Değişken   |
| @@   					| Sınıf Değişkeni   |
| @   					| Örnek Değişkeni   |
| A-Z   				| Sabit			    |
| :  					| Semboller		    |
		
	