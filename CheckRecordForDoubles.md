## UDL_CheckRecordForDoubles
Функция предназначена для проверки наличия дублей
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_CheckRecordForDoubles(
  Record: Вариантный;
  RequisiteNameArray: Вариантный;
  [RaiseException: Логический = True];
  DetailedRequisiteNameArray: Вариантный)`
### Параметры: 
* _Record_ - Запись справочника, IReference или ТКЭД IEDocument 
* _RequisiteNameArray_ - Массив имен реквизитов, по которым происходит проверка
* _RaiseException_ - Признак необходимости генерировать исключения в невизиуальном режиме работы 
* _DetailedRequisiteNameArray_ - Массив, где элемент это массив из двух элементов, первый элемент - номер детального раздела, а второй - массив имен реквизитов, по которым происходит поиск дублей 
 
### Возвращаемое значение: 
Нет
### Описание: 
Функция проверяет наличие дублей
### Пример: 
`UDL_CheckRecordForDoubles(Object; ArrayOf("Contract"); False; ; ArrayOf(ArrayOf(1; ArrayOf("ОргТ"))))`