Angular da var olan listemizi HTML sayfamizda gostermek icin ***ngFor** kullaniriz. ngFor kullanarak verilerimizi şu şekilde kullanıyorduk.

Bir component oluşturduğumuzda o komponentin klasörü içinde şu dosyalar bulunur:()

1) product.component.html
2) product.component.css
3) product.component.ts
4) product.component.spec.ts

Biz **product.component.ts** component dosyasına verimizi manuel olarak aşağıdaki şekilde tanımlarız:

`import { Component } from '@angular/core'`

`@Component({`

  `selector: 'app-product',`

  `templateUrl: './product.component.html',`

  `styleUrls: ['./product.component.css'],`

`})`

`export class ProductComponent extends OnInit {`

  `constructor () {};`

  `mainTitle: "Urunler";`

  `products: any [] = [`
    `{`

      `title: 'laptop',`

      `description: "asdf",`

      `id: 1`

    `},`

    `.........   // seklinde devam eden bir array var burada diye dusunelim.__`

  `]`
`}`

Burada products objesinin tipini **any[]** veri tipinde tanimladik. Bu array any[] array olmuş oldu. Bu durum güvenli bir kodlama yapmaktan uzaktır. Bu durumu güvenli bir hale gelirmek için:

Product klasörü içine yeni bir dosya ekleriz: **product.ts**

Bu typescript dosyası içerisine product verimizi tanımlarız.

`export class Product {`

    `id:number;`

    `title:string;`

    `description: string;`
    
`}`

Bu şekilde nesnemizi tanımladıktan sonra artık component içinde verileri tanımladığımız array in tipini de bu Product a dönüştürebiliriz:

`import { Product} from './product/'`     // Bu tanimladigimiz product u import ederek kullanabiliriz.

  `products: Product [] = [`
    `{`

      `title: 'laptop',`

      `description: "asdf",`

      `id: 1`

    `},`

    `.........   // seklinde devam eden bir array var burada diye dusunelim.__`

  `]`

Bu sayede tip güvenli gitmiş oluruz ve Product ı tek bir noktadan kontrol ederiz.