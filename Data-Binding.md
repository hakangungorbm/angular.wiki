Angular ın bize sunduğu en önemli özelliklerden birisi data binding dir. Angular framework un olmadığı bir ortamda HTML dokümanı üzerinde manipulasyon yapmamız için harici bir kaynaktan  verileri göndermek ve kullanıcıdan alınan girdileri aksiyona çevirmek (event listener lar ile)  gerekir.

Angular bu yaptığımız **pull / push** işlevini bizim adımıza yapar. Data Binding özelliği sayesinde html template üzerindeki kontroller ile ( **Örnek: {{name}}** ) component üzerindeki kontoller **senkron** şekilde çalışır.

Angular üzerinde 4 tip data binding vardır.

## 1) Interpolation (one way data binding)

`< h1 > {{customer.name}} < h1 > `

Componentin customer objesinin name alani html elemanı içerisinde gösterilir.

## 2) Property Binding  (one way data binding)

`<button type="submit" [disabled]="!onayForm.valid"> Tamamla < button>`

[] köşeli parantezler datayı bir html elamanına bağlamak için kullanılır. 

Örnek: 

Component te şöyle tanımlı bir sınıf var:

`export class ornekSinif {`

`this.imageURL : "http://pexels.image.jpg"`

`}`

HTML dosyamıza bunu şu şekilde bind ederiz:

`<img [src]="imageURL" />`

burda component içerisinde tanımlı olan imageURL değeri değiştiğinde HTML elementi olan src nin değeride değişecektir.

Aynı şekilde **[] köşeli parantezleri** kullanarak componentede veri gönderebiliriz. Örneğin people isimli bir componente veri göndermek istediğimizde:

`@Componet ({`

   `selector: 'app-people'`

   `template: '<people [person]="title"></people>`
              `<button (click)="changeTitle"></button>`
             `'   `
`})`

`export class PeopleComponent {`
   `title: "people uygulamasi"`
   `changeTitle() {`
       `this.title = "Angular People"`
   `}`
`}`




HTML elemanı property'sini component üzerindeki bir değere set etmektir. Yukarıdaki kod da: onay formundaki tüm kontroller sağlanmadıysa butonun disabled olması gerektiğini ifade ediyor ve bunu da butonun disabled property sine Component'in **onayForm.valid** değerini bind ederek sağlıyor.

## 3) Event Binding

`<li (click)=selectCustomer(customer)" > </li>`

Bu kod li elemanına bir click event'i bağladı ve component üzerindeki selectCustomer metoduna seçtiğimiz müşteri objesini gönderdi.

## 4) Two way Data Binding

Buradaki input değerleri component den input box , kullanıcının yaptığı değişikliklerden sonra ise input box dan geri component e gider. Her zaman en son değer kalır

![](http://www.infragistics.com/community/cfs-filesystemfile.ashx/__key/CommunityServer.Blogs.Components.WeblogFiles/dhananjay_5F00_kumar.twowaydatabinding/5076.img4.PNG)

![](https://angular.io/generated/images/guide/architecture/component-databinding.png)