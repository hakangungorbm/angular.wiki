Angular’ın ilk sürümünde **filter **adıyla ortaya konup, 2’nci sürümden itibaren **pipe **olarak adlandırılmış bir özellik var.
Herhangi bir veriyi, bileşen (component) tarafında kod yazmak gerekmeksizin, şablon (template) üzerinde başka biçme dönüştürebilmeye (transform) olanak verir. Hem de bunu, siz aksine uğraşmadığınız sürece, yüksek performansla ve kaynağı değişime uğratmaksızın (immutable) yapabilir. Üstüne üstlük, Angular’ın içerisinde hazır gelen pipelara ek olarak, son derece basit bir arayüzle custom (özel) pipe yaratabilir ve tüm pipeları bileşenlerinizde yeniden kullanabilirsiniz (reusable).

Ham veriyi değiştirmeksizin DOM’da istediğiniz gibi gösterebilme fikri oldukça çekici. Hele ki, bunu tüm bileşenlerde yeniden kullanılabilmek, harika!

Pipe sayesinde sınıfını tanımladığımız TypeScript dosyasına bulaşmadan, sadece pipe kullanarak servisten veri çekip, cache (önbellek) alıp, ekrana yazdırabiliriz.

## En Basit Haliyle Pipe Kullanımı

app.component.html dosyasını açıp içindekileri aşağıdaki kodla değiştirin:

`<pre>`

`<code>{{  {data: true} | json   }}</code>`

`</pre>`

Angular’ın içinde gelen bip pipe olan json, kendisine verilen (soluna yazılan) değişken veya JavaScript ifadelerini (expression) JSON olarak değerlendirip güzelleştirir (prettify) ve derleyiciye (compiler) iletir. Dolayısıyla bu kod sayfaya şunu yazdıracak:

`{`
  `"data": true`
`}`

**Not: Pipe lar | sembolüyle belirtilir.**

Angular 6’yla birlikte gelenlerin listesini aşağıda bulabilirsiniz:

## Built-in Pipes

Angular birçok built-in pipe ile gelir. Hepsi herhangi bir template (.html) içinde kullanılabilir.

Bir pipe, verinin görüntülenmesinde ince ayar yapmak için istediğimiz sayıda parametre alabilir.

Bir pipe a parametre eklemek için pipe isminden sonra iki nokta üst üste (:) koyarız ve ardından vereceğimiz parametre değerini (Örnek para birimi: **'EUR'** gibi) yazarız. Pipe birden fazla parametre kabul ediyorsa, vereceğimiz parametreler virgülle ayrılır (**Örnek:    1: 5**)

Aşağıdaki örnekte gelen tarih verisini parametre vererek istediğimiz formata sokuyoruz.

`<p>Hakan'ın doğum günü {{ birthday | date:"MM/dd/yy" }} </p>`

**Çıktısı:** Hakan'ın doğum günü 10/10/86

Angular ile gelen built-in pipe lar aşağıda listelenmiştir:

**async:** Observable veya Promiselerin yayınladığı son değeri gösterebilmenizi sağlar.

**currency:** Sayıları para birimi olarak gösterebilmenize olanak verir. Dili dikkate alır.

Örnek: `{{6589.23 | currency:"USD":true}}`  // true parametresi para biriminin işaretini getirir.

**date:** Date nesnesi, sayı veya ISO tarih metinlerini çeşitli tarih biçimlerinde gösterebilmenizi sağlar. Dili dikkate alır.

Örnek:  `{{todaydate | date:'d/M/y'}}`

**decimal:** Ondalık göstermede kullanılır. Dili dikkate alır.

Örnek: `{{ 454.78787814 | number: '3.4-4' }}`

**i18nPlural:** Çevirilerde tekil/çoğul gösterimlere yardımcı olur.

Örnek:

`@Component({`

  `selector: 'i18n-plural-pipe',`

  `template: `<div>{{ messages.length | i18nPlural: messageMapping }}</div>``

`})`
`export class I18nPluralPipeComponent {`

  `messages: any[] = ['Message 1'];`

  `messageMapping:`

      `{[k: string]: string} = {'=0': 'No messages.', '=1': 'One message.', 'other': '# messages.'};`

`}`

**i18nSelect**: Çevirilerde koşula göre gösterim yapabilmeyi sağlar.

Örnek:

`@Component(`

    `{selector: 'i18n-select-pipe', template: `<div>{{gender | i18nSelect: inviteMap}} </div>`})`

`export class I18nSelectPipeComponent {`

  `gender: string = 'male';`

  `inviteMap: any = {'male': 'Invite him.', 'female': 'Invite her.', 'other': 'Invite them.'};`

`}`

json: Yukarıda açıkladığım gibi içerisine verilen değeri json objesi şeklinde gösterir (key-value)

Örnek: `{{ jsonval | json }}`

**keyvalue:** Object ve Mapleri ngFor ile dönülebilir hale getirir. (Bu pipe sayesinde iterable olmayan js objeleri ve map ler key-value değerine sahip array e dönüştürülür ve bu sayede iterable olduğu için ngFor ile kullanılabilir.)

Object Örnek:

`<div *ngFor="let item of object | keyvalue">`

      `{{item.key}}:{{item.value}}`

`</div>`

Map Örnek:

`<div *ngFor="let item of map | keyvalue">`

      `{{item.key}}:{{item.value}}`

`</div>`

Bu yukarıdaki object ve map ler normalde component içinde şu şekilde tanımlı:

`export class KeyValuePipeComponent {`

  `object: {[key: number]: string} = {2: 'foo', 1: 'bar'};`

  `map = new Map([[2, 'foo'], [1, 'bar']]);`

`}`

Bu şekliyle ngFor gibi iterable değerler kabul eden directive ler ile çalışamadğımız için **keyvalue** pipe ını kullanırız. Bunlar arka planda key-value değerine sahip array objesine dönüşürler. Ve ngFor yapısı artık iterable olan bu arrayleri kullanabilir.

**lowercase:** Metnin tümünü küçük harfe çevirmeye yarar.

Örnek: `{{title | lowercase}}`

**uppercase:** Metnin tümünü büyük harflerle göstermeye yarar.

Örnek:  `{{title | uppercase}} `  

**percent:** Yüzde göstermek içindir. Dili dikkate alır.

Örnek: `{{00.54565 | percent}}`

**slice:** Dizi veya metinlerin bir bölümünü kırpıp almakta kullanılır.

Örnek: {{months | slice:2:6}}  // 9 tane değeri olan bir array in 3 den 6 ya kadar olan aralığını alır

**titlecase:** Her kelimenin ilk harfini büyük, diğerlerini küçük gösterir.

Örnek:  `{{somestring | titlecase}} ` 


Gördüğünüz gibi çok sayıda pipe var; ancak bunlar yetersiz. Kendi pipelarımızı oluşturmamız lazım.

Custom Pipe Oluşturma

Kendi pipe ımızı oluştururken console dan projenin src klasörüne gelir ve orada

`ng g pipe pluck`

komutunu kullanarak yeni bir pipe oluşturabiliriz.

oluşan **pluck.pipe.ts** dosyasınının içeriği şu şekildedir.

`import { Pipe, PipeTransform } from '@angular/core';`

`@Pipe({`

  `name: 'pluck'`

`})`

`export class PluckPipe implements PipeTransform {`

  `transform(value: any, key: string): any {`

    `return value == null ? undefined : value[key];`

  `}`

`}`

Kodumuzu açıklarsak:

* PluckPipe isimli sınıf (class) oluşturulmuş ve bu sınıf üzerinde kullanılan @Pipe dekoratörü sayesinde pluck isimiyle çağırılabilir bir pipe haline getirilmiş.

* PipeTransform arayüzünün (interface) gereği olan transform metodu, sınıfımızda tanımlanmış durumda.

* Bu metod **value** ve **key** isimli iki parametre alıyor. **İlki pipea geçirilen değer,** ikincisi ise pipea verilebilen parametre.