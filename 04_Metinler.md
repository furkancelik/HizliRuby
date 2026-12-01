#04.Metinler

##Metin Oluşturma

###String.new metodu
Rubyde herşey nesne olduğu için metinlerde String sınıfı ile oluşturulurlar.

` metin = String.new		#=> "" `

Örnekteki gibi new metoduna parametre göndermediğimiz için boş bir metin oluştu. (varsayılan olarak boştur).

```
 metin = String.new("Metin Oluşturmayı Öğreniyorum.")
 puts metin		#=>Metin Oluşturmayı Öğreniyorum.
 ```
 Parametre göndererek metni oluşturmuş olduk.
 
###Tırnak İşareti Kullanarak Metin Oluşturmak
Metin oluşturulurken en çok tercih edilen yöntem tırnak işareti yöntemidir.
tek tırnak ve çift tırnak kullanarak metin oluşturabiliriz.

```
tek_tirnak  = 'Yeni Metin Oluşturdum.'		#=> "Yeni Metin Oluşturdum."
cif_tirnak  = "Yeni Metin Oluşturdum."		#=> "Yeni Metin Oluşturdum."
```
Bu örnekte iki kullanım arasında hiçbir fark yoktur. Ama ikisidenaynı şey değildir fark karşımıza metin ifadelerine kod parçacığı gömülünce ortay açıkıyor.

Öncelikle nedir bu kod parçacağı gömme?

```
corba = 'Mercimek'
mesaj = 'En Sevdiğim Çorba,' + corba + ' Çorbasıdır.'
puts mesaj		#=> En Sevdiğim Çorba, Mercimek Çorbasıdır.
```

**Artı Operatörü (+)** Ruby Dilinde metinleribirleştirmek için kullanılır.

Bir diğer yöntem

```
corba = 'Mercimek'
mesaj = "En Sevdiğim Çorba, #{corba} Çorbasıdır."
puts mesaj		#=> En Sevdiğim Çorba, Mercimek Çorbasıdır.
```
Görüldüğü gibi iki örnekte aynı işi yapıyor. Ama ` #{} ` karakterini kullanınca 2.örnek daha rahat okunabiliyor ve gereksiz işlemlerden arındırılmış oluyor.

**#{} Karakteri ney mi?**
Bu karakterin kullanımı Ruby yorumlayıcısına süslü parantez arasında bir kod gömülü olduğunu söylüyor. Böylece yorumlayıcı String örneğini oluşturmadan önce
bu kodu yorumluyor ve geri sonucu (nesneyi) ilgili yerde kullanıyor.
` #{} ` Karakteri arasında her türlü kod parçasını kullabiliriz. Bu karakter arasında bir sınıf bile tanımlanıp kullanılabilir.

Şimdi tek tırnak ve çift tırnak kullanımı arasındaki farka bakacak olursak;

```
ad = 'Furkan'
tek_tirnak 	= 'Hoşgeldin, #{ad}!'		#=> "Hoşgeldin, \#{ad}!
cift_tirnak = "Hoşgeldin, #{ad}!"		#=> "Hoşgeldin, Furkan!
```
Görüldüğü gibi tek tırnak kullanarak tırnak içerisine kodlarımızı gömemiyoruz.
Sonuç olarak metnin içinde kod parçası gömülecekse çift tırnak kullanmalıyız.

###Kullanıcı Tanımlı Metin Sınırlayıcı İle Metin Oluşturmak
Bir diğer metin oluşturma yöntemi kullanıcı tanımlı metin sınırlayıcının kullanılmasıdır.
Bu sınırlayıcı ` %Q ` ve ` %q ` Karakteriyle temsil edilir.
Örnek olarak:

```
%Q{metin ifadesi}
```

yada 

```
%q{metin ifadesi}
```

Buradaki Q harfi **çift tırnağı** q harfi ise **tek tırnağı** temsil eder.

```
ad = "Furkan"
metin1 = %Q{Hoşgeldin, #{ad}!}		#=> Hoşgeldin, Furkan!
metin2 = %q{Hoşgeldin, #{ad}!}		#=> Hoşgeldin, #{ad}!
```

> %Q metin sınırlayıcısı yerine sadece % metin sınırlayıcısıda kullanılabilir

Metin sınırlayıcısı karakteri olarak sadece süslü parantez ` { } ` kullanmak zorunlu değildir.
onun yerine istediğimiz başka bir sınırlayıcı karakter belirleyebiliriz. Bu karakterin harf olmaması yada Ruby için özel anlamı olmaması gerekir (# karakteri gibi).
Önemli olan sınırlayıcı başında kullanılan karakter ile sınırlayıcı sonlanmalıdır Örnek olarak ` %Q[metin] ` , ` %<metin> ` , ` %q(metin) ` gibi.

> %Q ve %q karakterinden hemen sonra (boşluk bırakmadan) sınırlayıcı karakter girilmelidir.

##Heredoc Kullanımı

Çok satırlı ve içerisinde tırnak işaretleri geçen metinler oluşturulurken kullanılan bir yöntemdir. Ruby php gibi pek çok programlama dilinde mevcuttur.
Ruby'de kullanım şu şekildedir;

```
<<METIN
	#metinler buraya yazılacak...
METIN
```

Öncelikle ` << ` karakteri ile METIN (sınırlayıcı kelime) arasında boşluk olmamalıdır.
METIN olarak adlandırılan kısım istenilen herhangibir kelime , metin olabilir.
İlk sırada belirttiğimiz METIN ifadesi şunu söylemektedir bu ifadeyi bir daha gördüğünde orada metin bitmiştir.
En sondaki METIN satırın en başında olmalıdır boşluk olmamalıdır ama bu durumda bir zorunluluk yoktur sınırlayıcı bitişini girintili olarak yazmak istersek şu şekide kullanabiliriz.

```
<<-METIN
		#metinler buraya yazılacak...
	METIN
```

Görüldüğü gibi ` << ` karakteriyke sınırlayıcı metin arasında tire (-) işareti konulmalıdır.

**Heredoc kullanımı iç içe olarak da kullanabiliriz**

```
metin = <<METIN1 , <<METIN2
	Merhaba
METIN1
Dünya
METIN2

puts metin
```

program çalıştırılınca aşşağıdaki çıktıyı verecektir.

```
Merhaba
Dünya
```

Sınırlayıcı ifadeleri iç içe kullanırken tanımlama yapmak için en başta kaç tane olacaksa sırasıyla yazmak ve arasına virgül koymalıyız.
METIN1 sınırlayıcısı sonlanmak için ondan sonra açtığımız METIN2 sınırlayıcısının sonlanmasını bekleyecektir yani sağdan sola sınırlayıcıları sonlandırmalıyız.
Aslında burda oluşturduğumuz METIN1 ve METIN2 arasına virgül koyarak oluşturulduğu için bunlar bir diziye aktarılmış oldular daha detaylı bakmak için

```
puts metin.inspect		#=>["Merhaba\n","Dünya\n"]
```
Şeklinde çıktı alınır.


##Özel Karakter ve Karakter Gizleme

```
metin = 'İstanbul'u dinliyorum gözlerim kapalı'
print metin
```

yukarıdaki kod hata verecektir çünkü ilk tırnak işareti açıldıktan sonra ki ilk tırnak işaretine kadar metin olarak yorumlar
'İstanbul' yani buraya kadar metin olarka yorumlar ondan sonraki metinlere anlam veremez ve hata verir bu durumdan kurtulmak için
kullanacağımız karakter **ters bölü** karakteridir ( ` \ ` ).

Doğrusu:
```
metin = 'İstanbul\'u dinliyorum gözlerim kapalı'
print metin
```
Şeklinde güncellediğimizde sorunsuzca çalışacaktır 

** \ ifadesini nasıl metin olarak yazdıracağım?**

Ters bölü karakterini metin olarka yazdırmak için yine \ karakteriyle kaçma işlemi yapmalıyız yani.

```
metin = " \" \\ \" Karakterini Kullanmak.";
print metin		#=> " \ " Karakterini Kullanmak
```

Görüldüğü gibi " ifadesinden kaçmak için de \ kullandık \ karakterinden kaçmak içinde \ kullandık.

**Bazı Özel Karakterler**

| Ters Bölü Gösterimi   | Açıklama		 										|
| --------------------- | ----------------------------------------------------- |
| \a 					| Konsol Uygulamalarında "bip" sesi çıkmasını sağlar  	|
| \b  					| Geriye doğru bir karakter silme (backspace tuşu)		|
| \f 					| Form Besleme 											|
| \e 					| Escape Tuşu 											|
| \n 					| Yeni Satır 											|
| \r 					| Enter Tuşu 											|
| \s 					| Boşlul 												|
| \t 					| Sekme (Tab) 											|
| \v 					| Dikey Sekme - (\n ve \t birleşimi) 					|


##Metinlerle Birlikte Çalışmak

Rubyde bir metnin uzunluğunu (toplam karakter sayısını) öğrenmek için length ve size metodu kullanılır

```
metin = "metnin sayısınu bul ruby"
puts metin.length		#=> 24
puts metin.size			#=> 24
```

**count metodu kullanımı**
count metodu ile metin içinde aradığımız karakterden kaç tane var onu öğrenebiliriz.
Tek bir parametre ile kullanıldığında metin içinde her bir harften kaç tane olduğunu hesaplar
İki parametre ile kullanılırsa parametrelerdeki harflerin kesişimini alır ve bu kesişimdeki harflerden kaç tane olduğunu sayar.
Eğer ikinci parametrenin başında ^ işareti bulunuyorsa bu ifadeye negatiflik katar. İlk parametredeki harflerden ikinci parametredeki harfler çıkartılır ve kalan harflerden metin içinde kaç tane olduğu sayılır.
İki karakter arasında tire (-) işareti konuluyorsa bu karakterlerden bir seri oluşturulup seriye dahil olan tüm karakterler sayılır.

```
#Metin içinde kaç tane e var?
metin = "Bu bir test metnidir."
puts metin.count "e"		#=>2

#te metnini t ve e olmak üzere iki parçaya ayırıyor 
#ve her bir harfin kaç tane olduğunu sayarak topluyor.

puts metin.count "te"		#=>5

#te ve tr metinlerinin kesişimini alıyor 
#te ve tr metinlerinin kesişimi t harfi olur

puts metin.count "te","tr"		#=>3

#aşşağıdaki ifade ise t,e,sharflerinden 3 harflerini çıkartıyor
#geriye t ve s harfleri kalıyor.

puts metin.count "test","^e"		#=>4

#aşşağıda ise t harfinden kaç tane olduğunu buluyor 
#ve m den r ye kadar olan harflerden de
#(m,n,o,p,r) kaç tane olduğunu bulup topluyor

puts metin.count "tm-r"		#=>7
```


##Metinleri Birleştirme
Örnekle açıklayalım

```
ad = "Furkan"
soyad = "Çelik"

puts ad + " " + soyad		#=>Furkan Çelik

ad2 = "Hasan"
soyad2 = "Çelik"

puts ad2 << " " << soyad2		#=>Furkan Çelik
```
` + ` ve ` << ` metodları aynı işlemi yapıyor gibi gözüksede aralarında bir fark vardır

` + ` metodunu kullandıktan sonra ad ve soyad değişkenlerinin değeri değişmezken ` << ` metodunu kullandıktan sonra
ad2 değişkeninin değeri Hasan değil Hasan Çelik oldu.

Başka bir örnekle inceleyelim

```
gobek_adi = "Bekir"
ad = "Furkan"
soyad = "Çelik"

gobek_adi << ad << soyad

puts gobek_adi		#=>Bekir Furkan Çelik
puts ad				#=>Furkan
puts soyad			#=>Çelik
```

Görüldüğü gibi ` << ` operatörü en baştaki değişkenin değerini değiştirdi ve diğerlerinin değerini değiştirmedi 

**concat metodu**

Metinleri birleştimenin bir diğer yolu da concat metodudur.

```
a = "Merhaba"
b = "nasılsın"
c = "iyi misin?"

puts a.concat(b).concat(c)		#=>Merhaba nasılsın iyi misin?
puts a							#=>Merhaba nasılsın iyi misin?
puts b							#=>nasılsın
puts c							#=>iyi misin?
```

Örneğe bakıldığında concat metodunun ` << ` metodu ile aynı işlemi yaptığı görülmektedir.

**Farklı bir birleştirme yöntemi**

Örnek üzerinde inceleyelim

```
ad = "Furkan"
metin = "Merhaba " "#{ad}" ", hoş geldin!"
print metin		#=>Merhaba Furkan, hoş geldin!
```
Arada + ya da başkabir operatör yok!
Birde bunu inceleyelim

```
ad = "Furkan"
metin  = "Merhaba" , "#{ad}", ", hoş geldin"
print metin		#=>Merhaba Furkan, hoş geldin!
``` 

İki örnek arasındaki tek fark metinler arasına , (virgül) koymamız oldu.

` print metin.inspect `
dediğimizde ekran çıktısı
` #=> "[\"Merhaba \",\"Furkan\",\", hoş geldin!\"]" `
Görüldüğü gibi metin burda string değil bir dizi olmuş.

##Büyük/Küçük Harf Dönüşümü

**Büyük harfe çevirme upcase**

```
metin = "merhaba"
print metin.upcase		#=>"MERHABA"
print metin				#=>"merhaba"
```

Görüldüğü gibi upcase metodu kullanılarak metin harfleri büyük harfe çevrildi ama değişken bu durumdan etkilenmedi bunun için Rubyde özel metodlar var 
bunlar bang diye adlandırılıyor ve metod uygulanınca değişkenimizin değerine etki ediyor. şu şekilde inceleyebiliriz.

```
metin = "merhaba"
print metin.upcase!		#=>"MERHABA"
print metin				#=>"MERHABA"
```

upcase! metodunu kullandık ! ile biten metodlar bang! metodlarıdır bunlar dediğim gibi değişkenin değerini etkilerler metin değişkenimiz yeni değerini almış oldu.

**Küçük harfe çevirme downcase**

```
metin = "MERHABA"
print metin.downcase		#=>"merhaba"
print metin.downcase!		#=>"merhaba"
#downcase! metodu ile değişkenimizin değerini etkilemiş oluyoruz.
print metin					#=>"merhaba"
```

**swapcase Metodu**

swapcase metodu ile büyük harfleri küçük harflere küçük harfleri büyük harflere dönüştürüyoruz.

```
metin = "mErHaBa"
print metin.swapcase		#=>"MeRhAbA"
print metin.swapcase!		#=>"MeRhAbA"
print metin					#=>"MeRhAbA"
```



**capitalize Metodu**

capitalize metodu ile metnin sadece ilk harfini büyük diğerlerini küçük yapabiliriz.

```
metin = "bu Birinci cümle. Bu ikinci."
print metin.capitalize		#=>"Bu birinci cümle. bu ikinci."
print metin.capitalize!		#=>"Bu birinci cümle. bu ikinci."
print metin					#=>"Bu birinci cümle. bu ikinci."
```


##Alfabe Dışı Karakter Temizleme
Bazen metin içindeki alfabe dışı karakterlerin temizlenmesi gerekir (\f,\n,\r,\s,\t) boşluk karakterleri gibi.
bunun için 3 metod vardır.

**lstrip** metnin sadece sol tarafındaki alfabe dışı karakterleri temizler.
**rstrip** metnin sadece sağ tarafındaki alfabe dışı karakterleri temizler.
**strip** metodu her iki tarafdaki alfabe dışı karakterleri temizler.

```
metin = "   \t Merhaba   \r\n"
puts metin.lstrip.inspect		#=>"Merhaba   \r\n"
puts metin.rstrip.inspect		#=>"   \t Merhaba"
puts metin.strip.inspect		#=>"Merhaba"
```

##Başka Türden Veriyi Metne Dönüştürme

Herhangibir türden veriyi metne dönüştürmek için **to_s** metodundan faydalanılır.

```
5.to_s							#=> "5"
false.to_s						#=> "false"
[1,2,"elma","armut"].to_s		#=> "12elmaarmut"
puts :sembol.to_s				#=> "sembol"
PI = "3.1415"					#PI adında sabit tanımlandı
puts PI.to_s					#=> "3.14"
```

##Metni Diziye Dönüştürmek

Bir metin ifadesi belirli bir karakterlerle (boşluk, virgül, nokta vb.) ayrılmış bir biçimde ise ve bu ifadeyi diziye dönüştürmek istersek **split** metodu kullanılır.

Eğer ayırıcı karakter boşluk ise split metoduna herhangibir parametre göndermemize gerek yoktur.

```
metin = "Karpuz Muz Elma Armut"
metin.split			#=>["Karpuz","Muz","Elma","Armut"]
```

Eğer boşluk dışında bir ayırıcı karakter kullanılmışsa bu karakterin parametre olarak girilmesi gerekiyor.

```
metin = "Karpuz*Muz*Elma*Armut"
metin.split('*')			#=>["Karpuz","Muz","Elma","Armut"]
```

>Diziyi tekrar metin haline dönüştürmek istediğimizde yada herhangibir diziyi belirli bir karakterle metne dönüştürmek için **join** metodu kullanılır.
>join metodu dizilere tanımlı bir metottur metinlerde join metodu kullanılırsa hata alınır.

```
metin = "Karpuz*Muz*Elma*Armut"
metin.split('*')			#=>["Karpuz","Muz","Elma","Armut"]
metin.join('+')				#=>Karpuz+Muz+Elma+Armut
```


>Rubyde Metinlerle birlikte kullanılabilecek 100'den fazla metod mevcuttur
>Tüm metodlar için http://ruby-doc.org/core-2.2.1/String.html adresine bakabilirsiniz.

