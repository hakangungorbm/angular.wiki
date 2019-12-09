**PROBLEM:** Projeyi prod ortamı için derlemeye çalıştığımızda ( `ng build --prod`  komutu ile) 

ERROR in No template specified for component ModelList   hatasını alıyosak;

Sebebi: prod için projemizi webpack kullanarak derliyorsak, bu hatayı alırız. Bu durumda projemizde componentler şu şekildedir: prod ortamı için build almakta kullandığımız `@ngtools/webpack` require()'ı tetiklemiyor. Bunun yerine bir string ifade bekliyor. Component lerin template şablonlarında require yerine string ifade kullanmamız sorunu çözecektir.

Hataya Sebep Olan Component:

`@Component({`

	`selector: "eyc-time-control",`

	`template: require("./timeControl.component.html")`

`})`

Olması Gereken Şekli:

`"templateUrl: "./timeControl.component.html"`