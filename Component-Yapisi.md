Component oluşturmak için:

ng g component [Component Adı]

yada

ng generate component [Component Adı]

komutu kullanılır. Bu komutla "app" klasörü altına [Component Adı] adında bir klasör oluşur.

Bir komponent ana olurak bir .html bir .ts ve bir .sass dosyasından oluşur.

![](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwjX5YeBybnkAhUEr6QKHdjwD1sQjRx6BAgBEAQ&url=https%3A%2F%2Fhelpmecoder.com%2F2019%2F05%2F12%2Fangular-project-structure%2F&psig=AOvVaw14MjwCVYydxanuTbPuvi9w&ust=1567768952994004)

Not: componenti eklediğimizde arkaplanda component ana modülümüzün barındırıldığı **“app.module.ts”** dosyasına import edilecek ve **NgModule** içerisine deklare edilecektir.