Angular, bir tek sayfa üzerinde etkileşim sağlayabilmemiz için birbirinden bağımsız farklı parçalar üzerinde bizlere çalışma imkanı vermektedir. Dolayısıyla bu parçaları bir bütün olarak bir araya getirme ihtiyacı doğduğu vakitte de devreye modül yapıları girmektedir.

İşte farklı yapıları/bölümleri/parçaları vs. bir arada tutma ya da bir araya getirme görevini icra eden mekanizmamız modül yapısıdır.


Modül; Componentleri, servisleri vs bir araya getiren ve etkileşimlerini sağlayan ana mimaridir.

Bir angular uygulaması temel anlamda modülü tanır. Modül ise componenti tanır.

Bir angular uygulamasında **app** dizini altında **app.module.ts** isimli bir dosya var. Bu bizim ana modülümüzdür. İçeriği ortalama olarak:

`import { NgModule }      from '@angular/core';`

`import { BrowserModule } from '@angular/platform-browser';`

`import { ProductComponent } from './product/product.component';`

`@NgModule({`

  `declarations: [ 

            `AppComponent,`

            `ProductComponent`

   `],`

  `providers:    [ Logger ],`

  `imports: [ BrowserModule ],`

  `exports:      [ AppComponent ],`

  `bootstrap:    [ AppComponent ]`

`})`

`export class AppModule { }`

Ana modülümüzdür Angular’a uygulamanın nasıl birleştirileceğini söyleyen **AppModule** adlı kök modülünü tanımlar . 

Uygulamaya daha fazla bileşen ekledikçe, burada bildirilmeleri gerekir. Ayrıca bu kısım **@NgModule**’den türetilmiş olması gereklidir.

Yukarıda bulunan:

import { ProductComponent } from './product/product.component';

satırı **product** dizininde bulunan **product componenti** içinden **ProductComponent class** ını import et demek anlamına gelir. **declarations **içerisinede eklenir bu componentin adı. Uygulamamız bu sayede şunu anlıyor. Ben bu **AppModule ** modülü içerisinde **ProductComponent ** i kullanacağım diyor.

Product component içindeki **‘selector’** tag ına tanımlanan **<app-product></app-product>**  selectorunu projemizin istedigimiz herhangi bir yerinde kullanabiliriz.

Yukarıda bulunan:

`imports: [ BrowserModule ],`

satırında ise bu modül içerisinde kullanacağımız başka modülleri import ederiz. Oda aynı şekilde sayfanın en başında:

`import { BrowserModule } from '@angular/platform-browser';`

satırı ile import edilmiştir. Bu angular ın başka bir modülüdür ve bu modül içine import edilmiştir.

Yukarıda bulunan:

`bootstrap:    [ AppComponent ]`

satırında ise **bu modülün başlangıç komponentinin** **AppComponent** olduğunu söyleriz. (Buradaki bootstrap i twitter bootstrap ile karıştırmayalım.)

## main.ts

Bu AppModule ın angular uygulamamızın başlangıç modülü (bootstrap module) olduğunu main.ts içerisindeki:

`platformBrowserDynamic().bootstrapModule(AppModule) `

satırı ile uygulamamıza söyleriz. Bu otomatik olarak gelir. 