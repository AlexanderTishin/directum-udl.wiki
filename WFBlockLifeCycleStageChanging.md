## UDL_WFBlockLifeCycleStageChanging
Функция предназначена для изменения стадии ЖЦ документа или документов заданных в параметре блока по типовому маршруту. Функция используется в прикладных блоках типовых маршрутов
### Группа: 
UDL. Работа с типовыми маршрутами и ролями 
### Синтаксис: 
`UDL_WFBlockLifeCycleStageChanging(
  WorkFlowBlock: Вариантный;
  NewLifeCycleStageNameProperty: Строка;
  EDocProperty: Строка)`
### Параметры: 
* _WorkFlowBlock_ - Блок типового маршрута, значение предопределенной переменной Sender 
* _NewLifeCycleStageNameProperty_ - Имя параметра блока с значением новой стадии ЖЦ 
* _EDocProperty_ - Имя параметра блока с документом или коллекцией документов 

### Возвращаемое значение: 
Нет
### Описание: 
Функция изменяет стадию ЖЦ документа или документов заданных в параметре блока по типовому маршруту. 
### Пример: 
`UDL_WFBlockLifeCycleStageChanging(Sender; 'NewLifeCycleStageName'; 'EDocument')`