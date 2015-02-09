## UDL_AbortJobByWorkFlowBlockID
Функция предназначена для прекращения задания по ИД блока ТМ
### Группа: 
UDL. Работа с задачами и заданиями 
### Синтаксис: 
`UDL_AbortJobByWorkFlowBlockID(
  Task: Вариантный;
  WorkFlowBlockID: Целое число)`
### Параметры: 
* _Task_ - Задача, ITask  
* _WorkFlowBlockID_ - ИД блока типового маршрута
 
### Возвращаемое значение: 
Нет
### Описание: 
Функция прекращает задание по блоку с ИД, указанным в параметре WorkFlowBlockID
### Пример: 
`UDL_AbortJobByWorkFlowBlockID(Object; 12)`