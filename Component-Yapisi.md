Component oluşturmak için:

`ng g component [Component Adı]`

yada

`ng generate component [Component Adı]`

komutu kullanılır. Bu komutla **"app"** klasörü altına **[Component Adı]** adında bir klasör oluşur.

Bir komponent ana olurak bir **.html** bir **.ts** ve bir **.sass** dosyasından oluşur.

![](https://helpmecoder.com/wp-content/uploads/2019/05/AngularFlow-1-1024x466.png)

Not: componenti eklediğimizde arkaplanda component ana modülümüzün barındırıldığı **“app.module.ts”** dosyasına import edilecek ve **NgModule** içerisine deklare edilecektir.

Oluşturduğumuz componentin .ts dosyasının içi örnek(profil isminde bir component oluşturduğumuzu varsayalım) şu şekilde olur:

`import { Component, OnInit } from '@angular/core';`

`@Component({`

  `selector: 'app-profil',`

  `templateUrl: './profil.component.html',`

  `styleUrls: ['./profil.component.css']`

`})`

`export class ProfilComponent implements OnInit {`

  `constructor() { }`

  `ngOnInit() {}`

`}`

**Not: ** Dikkat ederseniz biz component oluştururken “profil” adını vermiştik. Angular CLI verdiğimiz component adını otomatik biçimlendirerek, verdiğimiz adın **baş harfi büyük olacak şekilde** ve sonuna **‘Component’** etiketini ekleyerek (ProfilComponent ismiyle) componenti oluşturmuştur.