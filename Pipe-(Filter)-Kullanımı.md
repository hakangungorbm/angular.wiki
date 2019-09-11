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

**date:** Date nesnesi, sayı veya ISO tarih metinlerini çeşitli tarih biçimlerinde gösterebilmenizi sağlar. Dili dikkate alır.

**decimal:** Ondalık göstermede kullanılır. Dili dikkate alır.

**i18nPlural:** Çevirilerde tekil/çoğul gösterimlere yardımcı olur.

**i18nSelect**: Çevirilerde koşula göre gösterim yapabilmeyi sağlar.

json: Yukarıda açıkladığım gibi içerisine verilen değeri json objesi şeklinde gösterir (key-value)

**keyvalue:** Object ve Mapleri ngFor ile dönülebilir hale getirir. (Bu pipe sayesinde iterable olmayan verilerle ngFor kullanabiliriz.)

lowercase: Metnin tümünü küçük harfe çevirmeye yarar.

percent: Yüzde göstermek içindir. Dili dikkate alır.

slice: Dizi veya metinlerin bir bölümünü kırpıp almakta kullanılır.

titlecase: Her kelimenin ilk harfini büyük, diğerlerini küçük gösterir.

uppercase: Metnin tümünü büyük harflerle göstermeye yarar.

Gördüğünüz gibi çok sayıda pipe var; ancak bunlar yetersiz. Kendi pipelarımızı oluşturmamız lazım.


PercentPipe

