# PHP-DS çok basittir. 16 adımda tamamen öğrenebilirsiniz :)

***

## Dosyalarımızın içeriğine bakalım:
***
### example-lang/TR.php :
```php
<?php
$dil= 
[
"sınıf_ismi"				=>		"örnek",
"F1"					=>		"Tanıt",
"F2"					=>		"Merhaba_de",
"$1"					=>		"Tanıtım"
];
```
***
### ornek.php :
```php
<?php
#PHP_DS SINIFINI ÇAĞIRALIM
$PHP_DS_LANGUAGE="TR";
include("../PHP-DS/PHP_DS.php");
#PHP_DS NESNESİNİ OLUŞTURALIM
$x = new PHP_DS_SUPPORTED("example-lang/TR.PHP");



//----------------------------------------------------------------------------------------------------
// Ayarlarımızı yapalım
//----------------------------------------------------------------------------------------------------
#Sınıf İsmi Değiştirme
$x->sınıf ="sınıf_ismi";
#Anahtar Tipi
$x->kullanım="nesne";
#Fonksiyon varsayılanı belirteçi
$x->fonksiyon_v="Bir_Fonksiyon";
#Değişken varsayılanı belirteçi
$x->değişken_v="Bir_Değişken";
//----------------------------------------------------------------------------------------------------
// Kodumuzu oluşturmaya başlayalım :)
//----------------------------------------------------------------------------------------------------
$x->kod='  
class sınıf_ismi
{
public $Bir_Değişken1="bu değişken boş";
public function Bir_Fonksiyon1()
{
  echo $this->Bir_Değişken1;
}
public function Bir_Fonksiyon2()
{
  echo "Merhaba<br>";
}
}
';

//----------------------------------------------------------------------------------------------------
// Ve kodumuzu kullanalım
//----------------------------------------------------------------------------------------------------
$x->ekle();
$y = new örnek;
$y->Tanıtım="Ben PHP-DS. PHP sınıfları için bir dil desteği paketiyim.";
$y->Merhaba_de();
$y->Tanıt();
```
***
1. PHP-DS dilini kullanmayı seçtik: ``$PHP_DS_LANGUAGE="TR";``
2. PHP_DS'yi dahil ettik: ``include("../PHP-DS/PHP_DS.php");``
3. PHP_DS'yi kullanmak için bir nesne oluşturduk:`` $x = new PHP_DS_SUPPORTED("example-lang/TR.PHP");``
4. Dil dosyamızda sınıf adını nasıl tanımladığımızı açıkladık:`` $x->sınıf="sınıf_ismi";``
5. Sınıfımızın bir nesne olarak kullanılabileceğini belirttik:`` $x->kullanım="nesne";``
> veya durağan: ``$x->kullanım="durağan";``
6. İşlevlerimizin sıralamasını nasıl yapacağımızı belirledik(Bir_Fonksiyon1,Bir_Fonksiyon2): ``$x->fonksiyon_v="Bir_Fonskiyon"; ``
7. Değişkenlerimizin sıralamasını nasıl yapacağımızı belirledik(Bir_Değişken1,Bir_Değişken2):`` $x->degişken_v="Bir_Değişken1";``
8. Sınıfımızı kodlamaya başladık: ``$x->kod='"<?php" '; etiketleri dışında kodumuz``
9. "class sınıf_ismi{" Yukarıdaki orijinal sınıf adıyla bir sınıf oluşturduk.
10. Tanımladığımız fonksiyon sırası ile bir fonksiyon yarattık. : 
``
public function Bir_Fonksiyon1()
{
  echo $this->Bir_Değişken1;
}``
11. Tanımladığımız fonksiyon dizisi ile bir işlev yarattık: ``public $Bir_Değişken="boş";``
12. PHP-DS Dil Desteğini başlattık: ``$x->ekle();``
13.Sınıfımızı dil desteği ile kullandık: ``$y = new örnek;`` --> örnek dili dil dosyasında belirledik.
14. Dil dosyasındaki değişkene bir değer atadık:  ``$y->tanıtım="Ben PHP-DS'im. PHP sınıfları için bir dil paketiyim.";``
15. Adını verdiğimiz fonksiyonu dil dosyasında çalıştırdık: ``$y->merhaba_de();``
16. Adını verdiğimiz fonksiyonu dil dosyasında çalıştırdık: ``Tanıt();``
