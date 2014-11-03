## UDL_CopyRequisiteValue
Функция предназначена для переноса значений из одной записи справочника в другую
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_CopyRequisiteValue(
  RecordTo: Вариантный;
  RecordFrom: Вариантный;
  RequisiteNameArrayTo: Вариантный;
  RequisiteNameArrayFrom: Вариантный;
  DetailNumberTo: Целое число;
  DetailNumberFrom: Целое число)`
### Параметры: 
* _RecordTo_ - Запись справочника, в которую переносятся значения, IReference 
* _RecordFrom_ - Запись справочника, из которой переносятся значения, IReference 
* _RequisiteNameArrayTo_ - Массив имен реквизитов, в которые переносятся значения 
* _RequisiteNameArrayFrom_ - Массив имен реквизитов, из которых переносятся значения 
* _DetailNumberTo_ - Номер табличного раздела, в который переносятся значения 
* _DetailNumberFrom_ - Номер табличного раздела, из которого переносятся значения 

### Возвращаемое значение: 
Нет
### Описание: 
Функция переносит значения из одной записи справочника в другую
### Пример: 
`Contract = References.ДГВ.GetObjectByCode(ContractCode)
CardRequisites = ArrayOf(
  'Организация'; 'Подразделение2'; 'Работник2'; 'Персона'; 'Employee'
)
UDL_CopyRequisiteValue(Object; Contract; CardRequisites; CardRequisites; ""; "")`