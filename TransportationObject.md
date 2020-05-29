Является подклассом [FunctionalObject](FunctionalObject).

Все объекты городской среды, связанные с транспортной инфраструктурой

## Подклассы:
* [AuxiliaryTrafficArea](AuxiliaryTrafficArea) - Вспомогательная зона.
  * [FillingStation](FillingStation) - Заправочная станция.
    * [PetrolFillingStation](PetrolFillingStation) - Бензозаправочная станция.
    * [AutogasFillingStation](AutogasFillingStation) - Газозаправочная станция.
    * [ChargingStation](ChargingStation) - Электрозаправка.
    * [MetroEntranceHall](MetroEntranceHall) - Наземный вестибюль станции метро.
  * [Stop](Stop) - Остановка общественного транспорта.
  * [TrafficLight](TrafficLight) - Светофор.
* [TransportationComplex](TransportationComplex) - Транспортный комплекс
  * [Road](Road) - Дорога.
  * [Track](Track) - Дорожка.
  * [Railway](Railway) - железная дорога.
  * [Pedestrian](Pedestrian) - Пешеходная зона.
  * [Square](Square) - Площадь.
* [TrafficArea](TrafficArea) - Проезжая часть.
  * [Crosswalk](Crosswalk) - Пешеходный период.
* [PublicVehicle](PublicVehicle) - Пассажирское транспортное средство.