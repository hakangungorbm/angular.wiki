## Yollar(İki nokta - Tek nokta - Tilda)

Dosyalara erişmek için yollar (İmport kullanırken)

../src/...... -> şeklinde devam edenler bir üst dizindeki klasöre

./src/......  -> şeklinde devam edenler aynı dizindeki klasöre

~/bootstrap/.... -> şeklinde devam edenler node_modules dizinine erişir.


Örnek: 

**import { ProductComponent } from './product/product.component';**

Örnek: CSS dosyası içine bootsrap ı import ederken

`import "~bootstrap/dist/css/bootstrap.min.css";`

şeklinde ekleriz.

## Global ve Local CSS Kullanımı

