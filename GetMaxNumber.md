## UDL_GetMaxNumber
Функция предназначена для получения очередного порядкового номера 
### Группа:
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetMaxNumber(
  Reference: Вариантный;
  NumberRequisiteName: Строка;
  CutRequisiteNameArray: Вариантный)`
### Параметры: 
* _Reference_ - Запись справочника, IReference или ТКЭД IEDocument 
* _NumberRequisiteName_ - Имя реквизита для порядкового номера 
* _CutRequisiteNameArray_ - Массив имен реквизитов с дополнительными разрезами для вычисления номера 

### Возвращаемое значение: 
Очередной порядковый номер
### Описание: 
Функция получает очередной порядковый номер
### Пример: 
`Object.Requisites("Ссылка2").Value = UDL_GetMaxNumber(Object; "Ссылка2"; ArrayOf("Contract"))`