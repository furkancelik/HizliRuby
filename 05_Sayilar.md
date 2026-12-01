#05.Sayılar

Rubyde herşey nesne olduğu için Rubyde sayı oluşturmak için de Numeric sınıfı kullanılır.

```
				    Numeric
			    ---| | | | |-------
			   /    /  |  \        \
			  /    /   |   \        \
			 /    /    |    \        \
	   Integer   Float | BigDecimal   Rational
	   /   \        Complex
 Fixnum    Bignum
 
```

Numeric sınıfı yukarıdaki gibi alt sınıfları içerir.
Integer sınıfı tamsayıları temsil etmek için kullanılır. Integer sınıfı Fixnum ve Bignum adında iki sınıf içerir.

```
p sayi = 2**30-1		#=> 1073741823
p sayi.class			#=> Fixnum

p sayi = 2**30			#=> 1073741824
p sayi.class			#=> Bignum
```

31bit içinde saklayabileceğimiz en büyük sayı 2**30-1 dir fixnum sınıfında saklanır sayı 1 artırıldığında fixnum sınırını aştığı için Ruby otomatik olarak sayıyı bignum sınıfına geçirmiştir.

Sayının okunabilirliğini arttırmak için ` _ ` kullanılır bu alt tire sayının deyerini değiştirmeyecektir.

```
p sayi = 1_234_567_890		#=> 1234567890
```

> Bir sayının bellekte kaç bayt yer kapladığını öğrenmek için ` size ` metodu kullanılır.

```
p 12.size	#=> 4
```

Sayı oluştururken dikkat edilmesi gereken şeylerden biriside onluk sistemdeki bir sayının sıfır ile başlamaması gerektiğidir.
Bir sayıyı başında sıfır kullanarak yazarsak Ruby bu sayıyı sekizlik (octal) sistemde bir sayı larak algılar.
Sayının içerisinde 0..7 aralığında rakamlar kullanırsak ruby bunu otomatik olarak onluk sisteme çevirir 7'den büyük bir rakam kullanıldığında
ise hata mesajı verir. Bununla beraber Ruby, ikilik (binary) ve onaltılık (hexdecimal) tabanındaki sayıları da kullanmamıza imkan tanır. 
Örnek olarak:

```
p sayi = 025			#=> 21
p sayi = 08

SyntaxError: (irb):2: Invalid octal digit
	from C:/Ruby/bin/irb:12:in '<main>'

p sayi = 0b10101100		#=> 172
p sayi = 0x1FB			#=> 507
p sayi = 0X1AB			#=> 427
	
```

Float sınıfını ise ondalık sayılarla çalışmak için kullanırız.
```
sayi = 3.14159
p sayi.class		#=> Float
```

Bilimsel gösterim olarak bilinen yöntemin Rubyde kullanımı şu şekildedir;

```
p sayi = 6.02e23		#=> 6.02e+23 
#(6.02*10^23) şeklinde ifade edilir.
```

Complex sınıfı karmaşık sayılar üzerinde çalışırken kullanılır ``a+bi ` şeklinde tanımlanırlar ve kullanılırlar.

```
p Complex(1)			#=> (1+0i)
p Complex(3,4)			#=> (3+4i)
p Complex(3.1,8.2)		#=> (3.1+8.2i)
```
**Bir sayıyı karmaşık sayıya çevirmek için `to_c` metodu kullanılır.**

Rational sınıfı ile rasyonel sayıları sınıfımıza dahil ederiz. İlk parametre pay ikinci parametre ise paydadır.
```
p Rational(1)					#=>(1/1)
p Rational(3,5)					#=>(3/5)
p Rational(20,36)				#=>(3/5)
p Rational(7,-5)				#=>(-7/5)
p Rational(0.1)					#=>(3602879701896397/36028797018963968)
p Rational('0.1')				#=>(1/10)
p Rational('2/3')				#=>(2/3)
p 0.3.rationalize				#=> (3/10)
```
Rasyonal sayı oluşturmak için bazı örnekler bu şekildedir. 3.satırda rasyonal sayının otomatik olarak sadeleştiği görülebilir.
5.satırda ise Float türünden bir sayıyı Rational türüne çevrildiğinde nasıl bir sonuç alacağını görüyoruz. Bu sonuç float türünden olan 
sayıların hafızada saklanma şeklinden kaynaklanmaktadır. Dönüşümü tam sayı olarak yapmak istersek 6 ve 7. satırlardaki gibi parametreyi metin olarak göndermeliyiz. Son satırdaki metod ise alternatif olarak kullanılabilir.

BigDecimal sınıfı ise yüksek hassasiyet gerektiren işlemler için kullanılır. Float tipinden olan sayıları bellekte saklanma şekillerinden kaynaklanan bazı problemler oluşabilir.
Aşşağıdaki örnekteki gibi Float türünden sayılarla çalışmak zaman zaman sorun oluşturabilir.

```
p 0.5-0.4			#=> 0.09999999999999998
p 0.4-0.1			#=> 0.03000000000000004
```

Bu sorunu çözmek için BigDecimal türü kullanılabilir. BigDecimal türü bir kütüphane olarak sunulmaktadır  **require** anahtar kelimesini kullanarak
kodumuza dahil etmemiz gerekmektedir.

```
require "bigdecimal"
sayi1 = BigDecimal.new("0.5")			#=> 0.5E0
sayi2 = BigDecimal.new("0.4")			#=> 0.4E0
sayi3 = sayi1-sayi2						#=> 0.1E0
p sayi3.to_f							#=> 0.1
```