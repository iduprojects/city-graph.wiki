Является подклассом [AreaObject](AreaObject).

Объекты, имеющие жесткую привязку к земле. Могут быть как конструкциями с фундаментом (объекты капитального строительства), так и без (гаражи и временные сооружения). В связи с этим все индивиды, которые наследуют свойства этого класса связаны с определенным земельным участком (класс [Land](Land)). Описание кадастрового номера дано в описании класса [CadastreNumber](CadastreNumber). Все характеристики содержатся в отдельном подклассе характеристик hasBuildingParameter.

## Подклассы:
* [TemporalBuilding](TemporalBuilding) - временные сооружения
* [Garage](Garage) - гаражи
* [CapitalConstruction](CapitalConstruction) - объекты капитального строительства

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

## Схема:

![](https://github.com/iduprojects/city-graph/blob/master/doc/img/building_ind.png)

![](https://github.com/iduprojects/city-graph/blob/master/doc/img/building.png)

## Компетентностные вопросы:
1. Какое положение дел обстоит с этажностью домов в городе, или на определённой области. Среднее и медианное значение этажности.
2. Насколько ответственно относятся управляющие организации/собственники к состоянию своих зданий. Как часто проводят капитальный ремонт.
3. Насколько древними являются постройки в данном районе.
