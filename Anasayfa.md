Angular, Google tarafından desteklenen, dünya genelinde yazılımcılar tarafından katkı sağlanan açık kaynak kodlu, javascript tabanlı MVC deseni üzerine kurgulanmış bir kütüphanedir.

Kısa ifadesi ile; dinamik web uygulamaları için yapısal bir framework’dür.

## Kurulum:

1) nodejs kurulu olmali (npm nodejs ile birlikte otomatik kurulur)

2) `npm install -g @angular/cli` (angular cli kurulmali)

Not: angular/cli kurulduktan sonra commond line da "ng" komutlari calismaya baslar.

3)Yeni bir proje olusturma: `ng new proje-adi`

4)Projenin ana dizinine gitme: `cd proje-adi`

5)Projeyi calistirma: `ng serve` (emberjs de: " ember s " komutu)

**Not:** Projeyi ozel bir port uzerinden yayina almak istersek: `ng serve --port 8081` komutunu kullanabiliriz (Bu sadece sunucuyu ayaga kaldirir. Tarayicida elle yazarak goruntuleriz)

**Not:** Projeyi dogrudan varsayilan tarayicida calistirmak istersek: `ng serve --open` komutunu kullanabiliriz.

**Not:** Projeyi dogrudan varsayilan tarayicida ve istedigimiz bir port uzerinden calistirmak istersek: `ng serve --open --port 8081` komutunu kullanabiliriz.

**Not:** Angular proje serve olduğu anda **"Angular Live Development Server"** belirttigimiz portu watch eder. Biz herhangi bir degisiklik yaptigimizda bu ekrana otomatik yansir. 

**Not:** Çalışan bir projeyi `CTRL + c`  komutu ile sonlandırabiliriz.

**Not:** Command Prompt da proje ana dizininde iken (Örnek: C:/Angular/YeniProje): `code .`  komutu ile projemizi VSCode editöründe açabiliriz.

**Not:** Bir angular projesinde **"src"** klasörü ana uygulama klasörüdür.

## Dosya Yapısı (File Structure)

Angular bir projenin dosya ve klasörlerin ne işe yaradığına bakalım:

**e2e(End to End)**

Unit teslerin ve diğer testlerin konfigürasyonuyla ilgili dosyaları içerir.

**node-modules**

Node.js aracılığıyla indirilen paketleri içerir.

**src**

Uygulamanın dosyaları bu klasörde mevcuttur. Önemlidir. Bizim çalışmalarımızın %95’i bu klasör içerisinde ceyran edecektir.

_src klasörü içerisindeki dosya ve klasörleri aşağıda tek tek tanımlamaktayız._

**app**

Bu klasörle ilgili bir sonraki yazımızda daha detaylı bir değerlendirmede bulunacağız.

**assets**

Uygulamayla ilgili tüm varlıklar(sass, css, image vs.) burada bulunmaktadır.

**environments**

Geliştirme ve yayına alma ortamıyla ilgili konfigürasyonu barındırır.

_environment.ts_
Geliştirme ortamı için konfigürasyonu sağlar.

_environment.prod.ts_
Yayın ortamı için konfigürsayonu sağlar.

**index.html**

Temel geliştirme sayfamızdır. Bu sayfa içinde **<app-root> </app-root>**  temel direktifi direktifini barındırmaktadır.

**main.ts**

Uygulamanın giriş noktası. Program.cs’si diyebiliriz. Uygulamanın compiler edilmesinden tutunda hangi modülün ana modül olarak ayarlanacağı bu yapı içerisinde belirtilir.

İçeriği örnek şu şekle benzeyebilir:

import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';
import { environment } from './environments/environment';
if (environment.production) {
  enableProdMode();
}
platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.log(err));

Yukarıdaki kod bloğuna göz atarsanız eğer “AppModule” isimli modülün başlangıç modülü olduğu belirtilmiştir. Tabi bu “AppModule” isimli modül, “src” -> “app” kombinasyonu içerisinde bulunmaktadır.

**polyfills.ts**

Uygulamadan önce tarayıcıya yüklenecek olan “polyfills” listesini tutmaktadır. Uygulamanın farklı tarayıcılarda olası desteklenmeme durumlarında devreye girmektedir.

**.editorconfig**

Editörle ilgili temel konfigürasyonları barındırır.

**package.json**

NPM ile indirilen paketleri tutar.

**tsconfig.json**

TypeScript compiler konfigürasyonunu tutar.