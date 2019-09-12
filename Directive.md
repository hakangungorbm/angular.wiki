Direktifler HTML attribute ve elementler ile ulaşılabilen yeniden kullanılabilir ve test edilebilir kod blokları oluşturmayı sağlar. Directive ler yardimiyla; DOM içindeki öğelere özel davranış eklemek için kendi yönergelerinizi tanımlayabilirsiniz.

Directivler componentleri kapsar. Her bir component özünde bir direktiftir.

Componentler, direktiflerin tüm özelliklerini barındırmakla birlikte aynı zamanda bir görünüme sahiptirler. Bu görünümden kasıt HTML arayüzüdür. Component html arayüzüne sahipken, direktifler html yapıları içerisinde kullanılan parçacıklardır. Aradaki farklardan biri budur.

Bir diğer fark ise bir component sade ve sadece bir tane html arayüzü ile ilişkiliyken, direktifler birden fazla html arayüzünde sınırsız sayıda dom nesnesi ile kullanılabilmekte ya da bir başka deyişle ilişkilendirilebilmektedir.

Angular da Directive ler 2 kısma ayrılır:

1. Structural directives

2. Attribute directives

## Structural Directives 

Bir html elemanına dinamik olarak başka html elemanlarının eklenmesi, ve kaldırılması gibi görevleri üstlenir.
Angular bünyesinde bulunan bazı Structural directivler:

### *ngIf - ngIf else - ngtemplate yapıları

Bir html elemanının koşula göre sayfaya eklenip eklenmemesi sağlanır.

Örnek Kullanım:

`<div *ngIf="result == success">Successfull</div>`

componentimizde ‘result’ adında bir değişkenimiz olduğunu düşünürsek, bu değişkenimizin ‘success’ değerinde olması durumda div elamanımız sayfada görüntülenecektir aksi durumda sayfaya eklenmiyecek.

Başka bir örnek: 

`<h3 *ngIf="products">{{title}}</h3> `

Üstteki satırda şunu söylüyoruz.

.ts dosyamızdaki component içerisinde tanımladığımız products değişkeninde bir veri varsa bu h3 tagı görünür olacak. Yok veri yoksa bu durumda h3 tag ı görünmez olur.

`<h3 *ngIf="products; else noProduct">{{title}}</h3> `

`<ng-template #noProduct>`

`<p>asfdasfd<p>`

`</ng-template>`

Not: **else** kullanımının **noktalı virgül (;) + else + template adı**  sıralamasında yapıldığına dikkat edelim.

Burada da şunu diyoruz. Eğer **products** değişkeninde bir veri varsa h3 tag ı göster. Yok eğer ürün yoksa bu durumda **noProduct** şablonunu görünür yap. Biz bu noProduct şablonunu yukardaki görüldüğü gibi hemen alt satıra yazdığımız gibi **<ng-template> kullanarak tanımlayabiliriz.**

### ng-template

ng-template, Component'ler gibi yeniden kullanılabilir şablonlar oluşturmamızı sağlar.  Ayrıca <ng-template> HTML’deki <template> elemanına benzer.

HTML de template yapılar biz çağırmadıkça sayfada görünmez fakat DOM'a yansırlar.

Angular da ise template yapıları biz sayfaya çağırmadıkça veya koşul gerçekleşmedikçe görünmezler. Ayrıca DOM'a da yansımazlar.

Örnek:

`<ng-template>Burasi bir templatedir</ng-template>  // Bu template Angular tarafindan DOM'a basilmayacaktir.`

Aşağıda, **#tmpl1** dom elemanının referansıdır. *ngTemplateOutlet directive’i tarafından çağırılarak sayfaya basılır:

`<ng-template #tmpl1>`

  `Burası bir Template'dir.`

`</ng-template>`

`<ng-container *ngTemplateOutlet="tmpl1"></ng-container>`

<ng-template>‘in **Loading gösterme amaçlı kullanılmasına** bazı projelerde denk gelebilirsiniz:

`<div class="items" *ngIf="items else loading">`

  `...`

`</div>`

`<ng-template #loading>`

  `<div>Yükleniyor...</div>`

`</ng-template>`

### ng-container

Az önce bahsettiğimiz **ng-template** sayfaya koşul gerçekleştiğinde yansımasına rağmen **ng-container** her daim sayfaya basılır, sayfaya basmak için herhangi bir koşula gerek yoktur. Fakat DOM’a ekstra bir düğüm eklemeden sadece kendi içeriğini sayfaya basar.

Örnek:

`<ng-container>`

    `Bu yazısı sayfaya basılacaktır.`

`</ng-container>`

Yeni Bir örnek daha:

Aşağıdaki örnek, items değişkeninin dolu olduğunu düşünürsek, ng-container‘ı anlamak için gayet güzel olacak:

`<table>`

  `<tbody>`

    `<ng-container *ngFor="let item of items">`

    `<tr *ngIf="item">`

      `<td></td>`

    `</tr>`

    `</ng-container>`

  `</tbody>`

`</table>`


### ng-content

Component’lerinizin içine component, HTML element vb. şeyleri taşımak için **<ng-content>** kullanılır.


### *ngFor

Döngü ile bir diziyi html elemanlarına eklememizi sağlar. Yapmamız gereken tek şey hangi dizinin kullanılacağını söylemek.

Örnek kullanımı :

`<ul>`

     `<li *ngFor="let item of items">{{item.name}}</li>`

`</ul>`

componentimizde **items** adında bir dizi olduğunu düşünürsek; bu dizi içinde var olan elemanların isimlerini tek tek listeliyecektir. Yani bildigimiz foreach döngüsü.

Not: **"let item of items"**  ifadesi ecmascript teki **for-of**  yapısı ile aynı yapıdır.

**example** adında bir component imizin olduğunu düşünelim. Bu component property olarak bir array alıyor. Bu array aşağıdaki örnekte göründüğü gibi statik olabilir veya çalışma zamanında REST-API'den veri alarak dinamik doldurulabilir.

`import { Component } from '@angular/core'`

`@Component({`

  `selector: 'app-example',`

  `templateUrl: './example.component.html',`

  `styleUrls: ['./example.component.css'],`

`})`

`export class ExampleComponent {`

  `array = [`

    `{`

      `guid: '900ea552-ef68-42cc-b6a6-b8c4dff10fb7',`

      `age: 32,`

      `name: 'Powers Schneider',`

    `},`
    `{`

      `guid: '880381d3-8dca-4aed-b207-b3b4e575a15f',`

      `age: 25,`

      `name: 'Adrian Lawrence',`

    `},`
    `{`

      `guid: '87b47684-c465-4c51-8c88-3f1a1aa2671b',`

      `age: 32,`

      `name: 'Boyer Stanley',`

    `},`
  `]`
`}`

İşte yukarıdaki array imizi bu component in **.html şablonunda** görüntülemek için ***ngFor** u kullanabiliriz. Array in her bir dizi elemanı için bir **< li >** oluşturmak istersek ngFor direktifini kullanabiliriz.

`<ul>`

  `<li *ngFor="let element of array">{{element.name}}, {{element.age}}</li>`

`</ul>`

**Dizinin Her Bir Elamanının İndeksini Almak**

Her bir elemanın indeksini almak için ngFor directive inin içine başka bir değişken tanımlarız. Tanımladığımız değişkeni istediğimiz gibi isimlendiririz. Şimdilik "i" diyelim. Dizinin o indexdeki değerini almak için, aynı zamanda bu dizine **"index"** keywordünü vermemiz gerekir. "index" kelimesi iterasyondaki geçerli elementin sırasını verir

`<ul>`

  `<li *ngFor="let element of array; let i = index">`

    `{{i}}. {{element.name}}, {{element.age}}`

  `</li>`

`</ul>`

Sonuç şu şekilde oldu:

* 1. Powers Schneider, 32
* 2. Adrian Lawrence, 25
* 3. Boyer Stanley, 32

**Array in İLK ve SON indekslerine erişmek**

Arrayin ilk ve son indekslerini, odd (çift sıradakileri) ve even (tek sıradakileri) bu indekslere ("firs")("last") diye değerler atayarak alabiliriz.  Değerler boolean tipindedir. 

index: number: "index" kelimesi iterasyondaki geçerli elementin sırasını verir

first: boolean: "first" degeri iterasyon ilk element üzerinde iken true değerini alır

last: boolean: "last" degeri iterasyon ilk element üzerinde iken true değerini alır

even: boolean: "even" degeri iterasyon tekli elementler üzerinde iken (1,3,5...) true değerini alır

odd: boolean: "odd" degeri iterasyon çiftli elementler üzerinde iken (2,4,6...) true değerini alır

**First ve Last Kullanımları Örnekle inceleyelim:**

`<div class="container">`

  `<table class="table table-responsive">`

    `<thead>`

        `<tr>`

          `<th>Index</th>`

          `<th>Actor Name</th>`

          `<th>Character Name</th>`

          `<th>Gender</th>`

          `<th>Status</th>`

        `</tr>`

    `</thead>`

    `<tbody>`

      `<tr *ngFor="let character of characters; `

                  `let i = index;`

                  `let first = first; `

                  `let last = last"`

                  `[ngClass]="{ first: first, last: last }">`

        `<td>{{ i }}</td>`

        `<td>{{ character.actor_name }}</td>`

        `<td>{{ character.character_name }}</td>`

        `<td>{{ character.gender }}</td>`

        `<td>{{ character.status }}</td>`

      `</tr>`

    `</tbody>`

  `</table>`

`</div>`

Çıktısı:

![](https://appdividend.com/wp-content/uploads/2019/02/Identifying-the-first-and-the-last-row-of-a-table.png)

**Even ve odd için örnek kullanım:**

`<div class="container">`

  `<table class="table table-responsive">`

    `<thead>`

        `<tr>`

          `<th>Index</th>`

          `<th>Actor Name</th>`

          `<th>Character Name</th>`

          `<th>Gender</th>`

          `<th>Status</th>`

        `</tr>`

    `</thead>`

    `<tbody>`

      `<tr *ngFor="let character of characters; `

                  `let i = index;`

                  `let even = even; `

                  `let odd = odd"`

                  `[ngClass]="{ odd: odd, even: even }">`  // Bu satır önemli (html elementine sınıf atar)

        `<td>{{ i }}</td>`

        `<td>{{ character.actor_name }}</td>`

        `<td>{{ character.character_name }}</td>`

        `<td>{{ character.gender }}</td>`

        `<td>{{ character.status }}</td>`

      `</tr>`

    `</tbody>`

  `</table>`

`</div>`

Çıktısı:

![](https://appdividend.com/wp-content/uploads/2019/02/How-to-stripe-a-table-using-even-and-odd.png)

Angular ile yapılan DOM manipülasyonları (silme, ekleme, değiştirme, güncelleme vs. ) normal JavaScript kodlarıyla yapılan manipulasyona kıyasla oldukça iyi performans sergiler.

Örneğin bir html sayfasında bulunan listenin yeniden oluşturulması genellikle üç durumdan birinde gerçekleşir:

* Array e bir öğe eklendiğinde
* Bir öğe arrayden kaldırıldığında
* Array de bulunan öğeler yeniden sıralandığında

ngFor direktifinin DOM manipülasyonu en aza indirgemek için, optimize edilmiştir. Örneğin, diziye bir öğe eklenirse, tüm liste yeniden oluşturmaz. Bunun yerine, yalnızca yeni eklenen öğe ilave edilir. Aynı şey, bir öğe diziden kaldırıldığında da olur. **Tüm bu optimizasyonu yapmak için en önemli şartı ngFor a gönderilecek olan objenin bir array içinde olmasıdır.** 

Burada önemli bir sorun daha ortaya çıkıyor. Kullandığımız array değiştiğinde (Örneğin: servisten son hali tekrar yüklendiğinde) liste gösterimi için oluşturulan tüm DOM tekrar güncellenmektedir. Eğer liste boyutu büyük ise tüm DOM'un yüklenmesi performans sorunu yaratabilir. Bu durumun önüne geçmek için aşağıdaki trackBy fonksiyonu yöntemini kullanırız.

### *ngFor ile trackBy Kullanımı

trackBy fonksiyonu listemizde sadece değişen elemanlar için DOM yüklemesi yapar. trackBy fonksiyonu unique bir özellik üzerinden çalışır. (Örneğin: id veya adi veya bir nesne vs. Ama tek bir tane özelliği alır)

Örneğin listemizde:

`[`

`{id: 1, adi: "hakan"},`

`{id: 2, adi: "gungor"}`

`]`

şeklinde bir listemiz olsun. Eğer rest api den bir sonraki aşamada:

`[`

`{id: 1, adi: "hakan"},`

`{id: 2, adi: "gungor"},`

`{id: 2, adi: "mehmet"}`

`]`

şeklinde bir liste gelirse DOM'da listemizin sadece 3. elemanı için güncelleme yapılacaktır.

`import {Component} from '@angular/core';`

`@Component({`

  `selector: 'app-root',`

  `templateUrl: './app.component.html',`

  `styleUrls: ['./app.component.scss']`

`})`

`export class AppComponent {`

  `erkekOgrenciler = [`

    `{id: 1, adi: 'Ali', not: 10)},`

    `{id: 2, adi: 'Veli', not: 10)},`

    `{id: 3, adi: 'Ahmet', not: 10)}`

  `];`


  `kizOgrenciler = [`

    `{id: 1, adi: 'Ayşe', not: 10)},`

    `{id: 2, adi: 'Fatma', not: 10)},`

    `{id: 3, adi: 'Hatice', not: 10)}`
`];`


  `trackByFn(index: number, kisi: number) {`
    `return kisi.id;`
  `}`

`}`

**Not:** Yukarıdaki tanımlamada **index: number** ifadesi sabittir. 

Şimdi ise componentin .html dosyasını açıp ngFor direktifimizi şu şekilde güncelliyoruz.

`<ul>`

`<li *ngFor="let kizlar of kizOgrenciler; trackBy : trackByFn"> {{kizlar.adi}}`

`</li>`

Bu durumda kizOgrenciler array i değişirse sadece değişen element üzerinde çalışır.

### *ngFor un Diğer Veri Tipleriyle Çalışması

ngFor tasarımı ve yapısı gereği sadece itarable verilerle çalışır. (Üzerinde gezinebildiğimiz array tarzı)

Peki ya verilerimiz "eski tip js nesneleri" veya "map" olursa bu durumda ne yaparız. Aşağıda *ngFor'un farklı veri yapılarıyla nasıl kullanılacağına dair bazı örnekler ekliyorum:

JS Nesneleri:

Verimizi düz JavaScript objelerinde saklayabiliriz. Bu objeler map gibi davranıyorlar ve bir key ile verilere erişme konusunda çok hızlılar. Burada tek dikkat etmemiz gereken kullandığımız js objelerini ngFor ile uyumlu hale getirmek için o objeyi bir array e dönüştürmemiz gerekir. Bu dönüştürme işini yapmanın en iyi yolu Angular PİPE lar (PİPE: Herhangi bir veriyi, component içinde kod yazmaya gerek kalmadan, şablon (template) üzerinde başka biçime dönüştürebilmeye (transform) olanak veren birer filtreleme diyebiliriz. )

`import { PipeTransform, Pipe } from '@angular/core'`

`@Pipe({ name: 'values' })`

`export class ValuesPipe implements PipeTransform {`

  `transform(value, args: string[]): any {`

    `let values = []`

    `for (let key in value) {`

      `values.push(value[key])`

    `}`

    `return values`

  `}`

`}`

Yukarıda pipe yardımıyla dönüştürdüğümüz veri .html şablon içerisinde şu şekilde kullanılabilir:

`<ul>`

  `<li *ngFor="let element of object | values"></li>`

`</ul>`


### [ngSwitch]

Bir değerin farklı koşullarına göre görüntülenme sağlayabiliriz.

Örnek kullanımı :

`<div [ngSwitch]="language">`

  `<p   *ngSwitchCase="'TR'"> Merhaba!</p>`

  `<p   *ngSwitchCase="'EN"> Hello!</p>`

  `<p   *ngSwitchCase="'FR'"> Bonjour!</p>`

`</div>`

language değerine göre uygun olan koşulu gösterecektir.

Direktifler başındaki *** (astiriks)** işaretleri, bu html elemanının arka planda <ng-template> tagı ile kaplanmasını sağlar bu tagın alanına göre neyin görüntülenip, görüntülenmeyeceğine karar verilir.


## Attribute Directives

Bir html elemanının görüntüsü ve davranışı değiştirmeye yarar. Angular bünyesinde bulunan bazı Attribute directivler:

**NgStyle** = ilgili elemana koşul bazlı satır içi stiller belirtebiliriz.

Örnek kullanımı :

`<div [ngStyle]="myConditionalStyles">`

   `content ... `

`</div>`

myConditionalStyles; koşullu stilleri tanımladığımız obje. Bunu da componentimizde bu şekilde tanımlayabiliriz:

`myConditionalStyles: {};`

`setStyles() {`

  `this.myConditionalStyles = {`

  `'font-style':  this.canSave      ? 'italic' : 'normal',`

  `'font-weight': !this.isUnchanged ? 'bold'   : 'normal',`

  `'font-size':   this.isSpecial    ? '24px'   : '12px'`

  `};`

`}`

bu şekilde divimiz içerisindeki stiller tanımladığımız koşullara göre değişiklik göstrecektir.
