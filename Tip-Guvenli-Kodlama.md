Angular da var olan listemizi HTML sayfamizda gostermek icin ***ngFor** kullaniriz. ngFor kullanarak verilerimizi şu şekilde kullanıyorduk. Component tanımlamamız:

`import { Component } from '@angular/core'`

`@Component({`

  `selector: 'app-product',`

  `templateUrl: './product.component.html',`

  `styleUrls: ['./product.component.css'],`

`})`

`export class ProductComponent extends OnInit {`

  `constructor () {};`

  `mainTitle: "Urunler";`

  `products: **any []** = [`
    `{`

      `title: 'laptop',`

      `description: "asdf",`

      `id: 1`

    `},`

    `.........   // seklinde devam eden bir array var burada diye dusunelim.__`

  `]`
`}`

asdf