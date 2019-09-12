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

ngFor uzun bir konu olduğu için farklı bir wiki sayfasında ayrıyetten ele alınmıştır.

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
