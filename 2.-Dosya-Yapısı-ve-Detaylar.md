Angular, Google tarafından desteklenen, dünya genelinde yazılımcılar tarafından katkı sağlanan açık kaynak kodlu, javascript tabanlı MVC deseni üzerine kurgulanmış bir kütüphanedir.

Kısa ifadesi ile; dinamik web uygulamaları için yapısal bir framework’dür.

## Dosya Yapısı (File Structure)

Angular bir projenin dosya ve klasörlerin ne işe yaradığına bakalım:

**e2e(End to End)**

Unit teslerin ve diğer testlerin konfigürasyonuyla ilgili dosyaları içerir.

**node-modules**

Node.js aracılığıyla indirilen paketleri içerir.

**.editorconfig**

Editörle ilgili temel konfigürasyonları barındırır.

**angular.json**

CLI hizmet ve test araçları, yapılandırma seçeneklerini içeren çalışma alanındaki tüm projeler için CLI yapılandırma varsayılan TSLint . 

**package.json**

NPM ile indirilen paketleri tutar. Projenin dependency leri ve ana scriptler burada tanimlanir.

**package-lock.json**

Bu dosya aslında package.json içinde yüklemek istediğimiz tüm paketleri şifreli bir şekilde saklıyor ve her npm install komutu yazıldığında eğer paket burada yazmıyor ise paketi yeniden indiriyor.

**tsconfig.json**

TypeScript compiler konfigürasyonunu tutar.

**src**

Uygulamanın dosyaları bu klasörde mevcuttur. Önemlidir. Bizim çalışmalarımızın %95’i bu klasör içerisinde ceyran edecektir.

## src klasörü ve içeriği

**src/assets**

Uygulamayla ilgili tüm varlıklar(sass, css, image vs.) burada bulunmaktadır.

**src/environments**

Geliştirme ve yayına alma ortamıyla ilgili konfigürasyonu barındırır. Belirli hedef ortamlar için yapılandırma seçeneklerini içerir. Varsayılan olarak adlandırılmamış bir standart geliştirme ortamı ve bir üretim ortamı vardır. Ek hedef ve çevre yapılandırmaları tanımlayabilirsiniz.

**src/index.html**

Temel geliştirme sayfamızdır. Bu sayfa içinde **<app-root> </app-root>**  temel direktifi direktifini barındırmaktadır.

**src/styles.css**

Bu yeni bir ozelliktir. Global css dosyasidir. Tum projede yuklenecek olan .css dosylarini buraya yazabilir veya buraya import edebiliriz.

Ornek:

`import "~bootstrap/dist/css/bootstrap.min.css";`

kodu yardimiyla **styles.css** dosyamiza **bootstrap.min.css** dosyamizi  import ettik. Artik boostrap.css projenin her yerinden erisilebilir olacak.

**src/main.ts**

Uygulamanın ana giriş noktasıdir. Program.cs’si diyebiliriz. Uygulamanın compiler edilmesinden tutunda hangi modülün ana modül olarak ayarlanacağı bu yapı içerisinde belirtilir.

İçeriği örnek şu şekle benzeyebilir:

`import { enableProdMode } from '@angular/core';`

`import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';`

`import { AppModule } from './app/app.module';`

`import { environment } from './environments/environment';`

`if (environment.production) {`

  `enableProdMode();`

`}`

`platformBrowserDynamic().bootstrapModule(AppModule)`

  `.catch(err => console.log(err));`


Yukarıdaki kod bloğuna göz atarsanız eğer “AppModule” isimli modülün başlangıç modülü olduğu belirtilmiştir. Tabi bu “AppModule” isimli modül, “src” -> “app” kombinasyonu içerisinde bulunmaktadır.

**src/polyfills.ts**

Uygulamadan önce tarayıcıya yüklenecek olan “polyfills” listesini tutmaktadır. Uygulamanın farklı tarayıcılarda olası desteklenmeme durumlarında devreye girmektedir.

**src/tsconfig.app.json ve src/tsconfig.spec.json**

TypeScript ve Angular template compiler seçenekleri de dahil olmak üzere çalışma alanındaki uygulamalar için varsayılan TypeScript yapılandırması.

## src/app klasörü ve içeriği :

**src/app/app.component.ts**

AppComponent adında uygulamanın ana komponentinin ana bilesenidir . Bu kök bileşenle ilişkilendirilen görünüm , uygulamanıza bileşenler ve hizmetler eklerken görünüm hiyerarşisinin kökü olur .

**src/app/app.component.html**

AppComponent ana komponentimizin HTML şablonunudur.

**src/app/app.component.css**

AppComponent ana componentimizin CSS stil sayfasıdır.

**src/app/app.component.spec.ts**

AppComponent ana componentimizin birim test sayfasıdır.

**src/app/app.module.ts**

Ana modülümüzdür
Angular’a uygulamanın nasıl birleştirileceğini söyleyen AppModule adlı kök modülünü tanımlar . Uygulamaya daha fazla bileşen ekledikçe, burada bildirilmeleri gerekir. Ayrıca bu kısım @NgModule’den türetilmiş olması gereklidir.

![](https://angular.io/generated/images/guide/architecture/compilation-context.png)





