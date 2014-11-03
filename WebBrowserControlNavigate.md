## UDL_WebBrowserControlNavigate
Функция предназначена для навигации в контроле веб-браузер
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_WebBrowserControlNavigate(
  Obj: Вариантный;
  WebBrowserName: Строка;
  URL: Строка)`
### Параметры: 
* _Obj_ - Запись справочника IReference или ТКЭД IEDocument 
* _WebBrowserName_ - Имя контрола веб-браузер 
* _URL_ - Адрес для навигации 

### Возвращаемое значение: 
Нет
### Описание: 
Функция отображает в контроле веб-браузер страницу, указанную в URL
### Пример: 
`UDL_WebBrowserControlNavigate(Object; "STWebBrowserControl1"; "http://www.google.com")`