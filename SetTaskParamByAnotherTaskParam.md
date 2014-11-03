## UDL_SetTaskParamByAnotherTaskParam
Функция предназначена для заполнения параметра задачи значением(ями) из другого параметра задачи.
### Группа: 
UDL. Работа с типовыми маршрутами и ролями 
### Синтаксис: 
`UDL_SetTaskParamByAnotherTaskParam(
  SourceTaskParam: Вариантный;
  DestTaskParam: Вариантный;
  [Mode: Строка = 'O'])`
### Параметры: 
* _SourceTaskParam_ - Параметр источник IWorkflowParam , откуда копируются значения 
* _DestTaskParam_ - Параметр приемник IWorkflowParam , куда копируются значения 
* _Mode_ - Режим копирования значений. Имеет смысл только если DestTaskParam является параметром-коллекцией:
 * O - если требуется перезаписать значения параметра DestTaskParam значениями из SourceTaskParam
 * При другом значении Mode происходит добавление значений параметра SourceTaskParam в параметр DestTaskParam 
 
### Возвращаемое значение: 
Нет
### Описание: 
Функция заполняет параметр задачи значением(ями) из другого параметра задачи.
* SourceTaskParam - если параметр-коллекция и DestTaskParam - тоже параметр-коллекция, то в зависимости от значения Mode перезаписываются или дописываются значения в параметре DestTaskParam
* SourceTaskParam - если параметр-коллекция, а DestTaskParam - параметр не коллекция, то в параметре DestTaskParam указывается значение первого элемента из параметра SourceTaskParam
* SourceTaskParam - если параметр не коллекция, а DestTaskParam - параметр-коллекция, то в зависимости от значения Mode в первый элемент параметра DestTaskParam указывается значение из параметра SourceTaskParam, или добавляется новое значение в коллекцию DestTaskParam из параметра SourceTaskParam 
* SourceTaskParam - если параметр не коллекция и DestTaskParam - параметр не коллекция, то в значение параметра DestTaskParam указывается значение из параметра SourceTaskParam 

### Пример: 
`DestParam = Object.WorkflowParams.ValueByName("ГоловнаяОрганизация")
SourceParam = Object.WorkflowParams.ValueByName('ГоловнаяОрганизацияИзИнициатор')
UDL_SetTaskParamByAnotherTaskParam(SourceParam; DestParam; 'O')`