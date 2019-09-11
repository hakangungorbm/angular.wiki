Angular’ın ilk sürümünde **filter **adıyla ortaya konup, 2’nci sürümden itibaren **pipe **olarak adlandırılmış bir özellik var.
Herhangi bir veriyi, bileşen (component) tarafında kod yazmak gerekmeksizin, şablon (template) üzerinde başka biçme dönüştürebilmeye (transform) olanak verir. Hem de bunu, siz aksine uğraşmadığınız sürece, yüksek performansla ve kaynağı değişime uğratmaksızın (immutable) yapabilir. Üstüne üstlük, Angular’ın içerisinde hazır gelen pipelara ek olarak, son derece basit bir arayüzle custom (özel) pipe yaratabilir ve tüm pipeları bileşenlerinizde yeniden kullanabilirsiniz (reusable).

Ham veriyi değiştirmeksizin DOM’da istediğiniz gibi gösterebilme fikri oldukça çekici. Hele ki, bunu tüm bileşenlerde yeniden kullanılabilmek, harika!

Pipe sayesinde sınıfını tanımladığımız TypeScript dosyasına bulaşmadan, sadece pipe kullanarak servisten veri çekip, cache (önbellek) alıp, ekrana yazdırabiliriz.

## En Basit Haliyle Pipe Kullanımı

app.component.html dosyasını açıp içindekileri aşağıdaki kodla değiştirin:

`<pre>`

`<code>{{  {data: true} | json   }}</code>`

`</pre>`