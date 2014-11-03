## UDL_GetRecordFamilyByCode
Функция предназначена для получения ИД всех записей справочника одного семейства.
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetRecordFamilyByCode(
  RecordCode: Строка;
  ReferenceName: Строка;
  LeadRequisiteName: Строка)`
### Параметры: 
* _RecordCode_ - Код одной из записи семейства. 
* _ReferenceName_ - Имя справочника 
* _LeadRequisiteName_ - Имя реквизита, по которому вычисляется иерархия в семействе 

### Возвращаемое значение: 
Список ИД всех записей справочника семейства, типа IStringList.
### Описание: 
Функция получает ИД всех записей справочника одного семейства, среди которых есть запись с кодом ContractCode.
### Пример:  
`// Открыть семейство договоров
Family = UDL_GetRecordFamilyByCode(Object.SYSREQ_CODE; "ДГВ"; "Contract")
Family.Delimiter = ","
// Открыть спр. Договоры с дополнительным условием
AddWhere = Format("%s.Analit in (%s)"; ArrayOf(Object.SQLTableName; Family.DelimitedText))
Справочник("ДГВ";;;; AddWhere; 'Список';;;;;;;; Object.ViewName;;)`