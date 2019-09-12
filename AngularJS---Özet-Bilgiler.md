## Yollar(İki nokta - Tek nokta - Tilda)

Dosyalara erişmek için yollar (İmport kullanırken)

../src/...... -> şeklinde devam edenler **bir üst dizin** deki klasöre

./src/......  -> şeklinde devam edenler **aynı dizin** deki klasöre

~/bootstrap/.... -> şeklinde devam edenler **node_modules dizini** ne erişir.


Örnek: 

**@import { ProductComponent } from './product/product.component';**

Örnek: CSS dosyası içine bootsrap ı import ederken

`@import "~bootstrap/dist/css/bootstrap.min.css";`

şeklinde ekleriz.

## Console Kullanarak Projeyi VSCode IDE sinde Açma

consoledan uygulamamızın bulunduğu dizinde iken:

`code .`

komutunu kullanarak doğrudan bu klasörün Visual Studio Code ide sinde proje olarak açılmasını sağlayabiliriz.

## Global ve Local CSS Kullanımı

**Global css** dosyamız styles.css dosyasıdır. Bu dosyaya .css kodları yazabilir veya bir başka .css dosyasını import edebiliriz.

**bootstrap, font-awesome** gibi css dosyalarini bu dosyamiza import ederiz.

Twitter Bootstrapi projemizde kullanmak icin once npm uzerinden install ediyoruz:

`npm install bootstrap`
`npm install font-awesome`

Bu sayede projemize yuklendiler. Sonrasinda

`@import "~bootstrap/dist/css/bootstrap.min.css";`

kodu yardimiyla **styles.css** dosyamiza bootstrap.min.css dosyamizi import ettik.

Artik boostrap.css projenin her yerinde çalışır olacak.

**Local css **dosyalarımız ise her componentin kendi .css dosyasıdır.

Örneğin **product.component.css** dosyası içine yazdığımız css kodları sadece bu komponent içinde çalışır.

Aynı şekilde ana component imiz olan **app.componenet.css** içinde yazdığımız css kodlarıda ana komponentin dahil olduğu her yerde geçerli demektir.

