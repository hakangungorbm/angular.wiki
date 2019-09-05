Normal bir componentin şablonunda:

`@Component({`

`selector: 'app-profil',`

`templateUrl: './profil.component.html',`

`styleUrls: ['./profil.component.css']`

`})`

şeklinde bir tanımlama yapılır ve bu componentin .html inin **profil.component.html**  dosyası olduğu belirtilir. Biz bu .html dosyasını kullanmak yerine hemen bu satırda inline html tanımlayabiliriz. Bu tanımlamayı yaparken ecmascript teki **Template Literal** yapısını kullanırız ve yukarıdaki satırı şu şekilde değiştirebiliriz:

@Component({

selector: 'app-profil',

templateUrl:

`

<p>{{name}}</p>
<p>{{surname}}</p>

`,

styleUrls: ['./profil.component.css']

})

Bu kullanima inline template kullanimi denir.