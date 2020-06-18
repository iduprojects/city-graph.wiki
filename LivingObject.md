Является подклассом [FunctionalObject](FunctionalObject).

Объекты, основная функция которых - проживание людей. В соответствии с этим, большинство атрибутов этого класса описывают свойства объекта, относящиеся к качеству проживания (наличие отопления и т.д.). Все характеристики содержаться в отдельном подклассе характеристик hasLivingObjectParameter. 

## Подклассы:
* [TallMultyApt](TallMultyApt) - высотное жилое строение
* [Apartment](Apartment) - квартира
* [MultyAptHouse](MultyAptHouse) - многоквартирный дом
* [Townhouse](Townhouse) - таунхаус
* [House](House) - частный дом

## Атрибуты:

|Тип | Имя | Описание |
| ------------- | ------------- | ------------- |
| boolean| hasAutoBoilerRoom| Наличие автономной котельной|  
| boolean| hasCentralHotWaterGas| Наличие горячего водоснабжения от газовых колонок| 
| boolean| hasCentralHotWaterWoods| Наличие горячего водоснабжения от дровяных колонок| 
| boolean| hasNotCentralGas | Наличие не центрального газоснабжения|
| boolean| hasStoveHeating| Наличие печного отопления|
| boolean| hasCentralGas| Наличие центрального газоснабжения|  
| boolean| hasCentralHotWater| Наличие центрального горячего водоснабжения| 
| boolean| hasCentralHeating| Наличие центрального отопления|
| boolean| hasCentralElectricity| Наличие центрального электроснабжения|
| Integer| hasInhabitableArea| Площадь жилых помещений| 
| Integer| hasUninhabitableArea| Площадь нежилых помещений|  
| Integer| hasCommunalFacilitiesArea| Площадь помещений, входящих в состав общего имущества| 
| Integer| hasResidentNumber| Количество проживающих| 
| [BuildingSeries](BuildingSeries)| hasBuildingSeries | Серия здания, отсылающая на объект одноимённого класса |
| [SportsObject](SportsObject), [PublicObject](PublicObject)| hasPublicAmenity | Какими элементами благоустройства обладает жилой объект. Данный атрибут отсылает на объект другого класса (например класса “спортивный объект”)|
| Integer| hacAgeGroupPercentage| Процент жителей по возрасту|  
| Integer| hacSocialGroupPercentage| Процент жителей по социальной группе| 
| Integer| hasRooms_x| Группа атрибутов, каждый из которых отражает количество квартир с заданным количеством комнат (x - от 1 до 7)| 
| Integer| hasRoomsCommunal_x | Группа атрибутов, каждый из которых отражает количество квартир с заданным количеством комнат (x - от 2 до 7)|


## Схема:
![](https://github.com/iduprojects/city-graph/blob/master/doc/img/living_ind.png)

![](https://github.com/iduprojects/city-graph/blob/master/doc/img/living_obj.png)

## Компетентностные вопросы:
1. Какой дом, удовлетворяющий выбранным условиям, обладает наибольшим количеством элементов благоустройства. 
2. Сколько суммарно людей проживает в аварийных зданиях.