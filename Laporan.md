1) What the "problems" do you find using Code Analysis related to software security and explain why these happen;
---
78:org.owasp.webgoat.HammerHead.httpDateFormat isn't final but should be<br>
kategori : malicious code vulnerability<br>
why this happen:kode tidak dilengkapi dengan atribut final sehingga rentan terhadap exploitasi oleh program jahat (malicious code)
---
89:org.owasp.webgoat.HammerHead.properties isn't final but should be<br>
kategori : malicious code vulnerability
why this happen : sama dengan penjelasan diatas
---
53:org.owasp.webgoat.session.Screen.MAIN_SIZE isn't final but should be<br>
kategori : malicious code vulnerability
why this happen : sama dengan penjelasan diatas
---
134:Empty database password in org.owasp.webgoat.session.DatabaseUtlities.getHsqldbConnection(String, WebgoatContext)<br>
kategori : Security
why this happen : menggunakan password default pada koneksi database, yaitu string kosong.
---
51:Empty database password in org.owasp.webgoat.session.UserDatebase.open()<br>
kategori : Security
why this happen : sama dengan penjelasan diatas
---
998:org.owasp.webgoat.session.CreateDB.createTransactionTable(Connection) passes a nonconstant String to an exacute method on an SQL statement<br>
kategori : Security
Why this happen: string data dianggap tidak aman karena berpotensi SQL injection. mengapa findbugs menganggap ini tidak aman meskipun string data diisi secara hardcode? karena pada kenyataannya, data transaksi akan berasal dari input user, bukan hardcode, sehingga metode input string data langsung tanpa sanitasi atau prepared statement itu berbahaya. 
---
90:owasp.webgoat.session.UserDatabase.getTableCount(String) passes a nonconstant String to an execute method on an SQL statement<br>
kategori : Security
explanation : string input tidak disanitasi dengan aman atau tidak menggunakan cara yang aman dalam memproses input user dalam eksekusi sintax SQL

***

### 2) What kind of test cases need to be written to test issues in the category “security” and “malicious code vulnerability”;
saya kurang mengerti dibagian ini pak, karena saya belum begitu familiar dengan java dan penggunaan J-Unit.
berikut adalah contoh kasus pada bug yang ada :
---
134:Empty database password in org.owasp.webgoat.session.DatabaseUtlities.getHsqldbConnection(String, WebgoatContext)
test case : dengan penggunaan password default pada koneksi database, yaitu string kosong, maka attacker hanya perlu menebak username untuk masuk kedalam sistem
---
51:Empty database password in org.owasp.webgoat.session.UserDatebase.open()
test case : sama dengan penjelasan diatas
---
998:org.owasp.webgoat.session.CreateDB.createTransactionTable(Connection) passes a nonconstant String to an exacute method on an SQL statement
test case : attacker memasukkan string yang mengandung special character (bisa kode program atau sintax SQL) sehingga dianggap bagian dari program dan akan dieksekusi
---
90:owasp.webgoat.session.UserDatabase.getTableCount(String) passes a nonconstant String to an execute method on an SQL statement
test case : sama dengan penjelasan diatas


***


### 3) What fixes have you done to resolve issues in the category.
78:org.owasp.webgoat.HammerHead.httpDateFormat isn't final but should be
fixes : menambahkan atribut final atau mengganti protected dengan private
---
89:org.owasp.webgoat.HammerHead.properties isn't final but should be
fixes : sama dengan penjelasan diatas
---
53:org.owasp.webgoat.session.Screen.MAIN_SIZE isn't final but should be
fixes : sama dengan penjelasan diatas
---
134:Empty database password in org.owasp.webgoat.session.DatabaseUtlities.getHsqldbConnection(String, WebgoatContext)
fixes : mengganti password default (string kosong) dengan password baru yang bukan string kosong
---
51:Empty database password in org.owasp.webgoat.session.UserDatebase.open()
fixes : sama dengan penjelasan diatas
---
998:org.owasp.webgoat.session.CreateDB.createTransactionTable(Connection) passes a nonconstant String to an exacute method on an SQL statement
fixes : menggunakan prepared statement untuk input data transaksi
---
90:owasp.webgoat.session.UserDatabase.getTableCount(String) passes a nonconstant String to an execute method on an SQL statement
fixes : menggunakan prepared statement untuk input nama tabel