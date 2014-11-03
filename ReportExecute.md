## UDL_ReportExecute
Функция предназначена для формирования отчетов
### Группа: 
UDL. Работа с отчетами 
### Синтаксис: 
`UDL_ReportExecute(
  ReportName: Строка;
  ReportParams: Вариантный;
  ReportDestination: Целое число;
  FileName: Строка)`
### Параметры: 
* _ReportName_ - Имя отчета 
* _ReportParams_ - Параметры отчета. 
ArrayOf(
ArrayOf("Парамер1"; "Значение1");
ArrayOf("Парамер2"; "Значение2")
) 
* _ReportDestination_ - Направление вывода отчета TReportDestination = ( rdWindow = 0 (На экран), rdFile = 1 (В файл) ) 
* _FileName_ - Имя файла, в который будет сохранен отчет. Имеет смысл если ReportDestination = rdFile 

### Возвращаемое значение: 
Нет
### Описание: 
Функция формирует отчет.
### Пример: 
`UDL_ReportExecute(ReportName; ArrayOf(ArrayOf(ParamName; ParamValue)); rdFile; FileName)`