Является подклассом [Building](Building).

Объектами капитального строительства являются сооружения имеющие фундамент (или иную конструкцию, жестко связывающую их с землей), к таковым не относятся гаражи, лавочки и собираемые сцены.

## Атрибуты:

|Тип | Имя | Описание |
| ------------- | ------------- | ------------- |
| Integer| hasHeight| Высота|  
| DataTime| hasYearConstuction| Год постройки| 
| Integer| hasStairsAmount| Количество лестниц| 
| Integer| hasLiftAmount | Количество лифтов|
| String| hasAddress| Адрес| 
| DataTime| hasYearRepair| Последний год ремонта|  
| String| hasBuildingDescription| Описание сооружения| 
| Integer| hasFloors| Количество этажей| 
| Integer| hasMaxFloors | Количество этажей (максимально) - наследуемое от hasFloors свойство |
| Integer| hasMinFloors| Количество этажей (минимально) - наследуемое от hasFloors свойство| 
| [MajorRenovation](MajorRenovation)| hasMajorRenovation| Атрибут отсылает на индивид класса [MajorRenovation](MajorRenovation) и отображает данные о прошедшем в сооружении капитальном ремонте |  
| [Land](Land)| hasLand| Атрибут отсылает на индивид класса [Land](Land), таким образом соотнося сооружение и определенным земельным участком| 
| [CadastreNumber](CadastreNumber)| hasCadastralNumber| Кадастровый номер| 
| boolean| hasFailureStatus | Является ли сооружение аварийным|