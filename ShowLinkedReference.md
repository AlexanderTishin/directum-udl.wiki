## UDL_ShowLinkedReference
Функция предназначена для отображения связанного с текущим справочника
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_ShowLinkedReference(
  Reference: Вариантный;
  LinkedReferenceName: Строка;
  ParamList: Вариантный)`
### Параметры: 
* _Reference_ - Запись справочника, IReference 
* _LinkedReferenceName_ - Имя связанного справочника 
* _ParamList_ - Список параметров для связанного справочника, IList 

### Возвращаемое значение: 
Нет
### Описание: 
Функция отображает связанный с текущим справочник
### Пример:
`UDL_ShowLinkedReference(Object; "РАБ"; nil)`