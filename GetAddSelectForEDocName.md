## UDL_GetAddSelectForEDocName
Функция предназначена для получения строки AddSelect для вычисления наименования документа по ИД
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddSelectForEDocName(
  EDocNameRequisite: Строка;
  EDocIDRequisite: Строка;
  Reference: Вариантный)`
### Параметры: 
* _EDocNameRequisite_ - Имя реквизита, в котором отображается наименование документа 
* _EDocIDRequisite_ - Имя реквизита, в котором хранится ИД документа 
* _Reference_ - Справочник, IReference 

### Возвращаемое значение: 
Строка AddSelect для использования в функции ChangeReferenceDataset()
### Описание: 
Функция возвращает строку AddSelect для вычисления наименования документа по ИД
### Пример: 
`AddSelect = UDL_GetAddSelectForEDocName("СтрокаНС"; "Ссылка"; Object)`