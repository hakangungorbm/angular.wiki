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


