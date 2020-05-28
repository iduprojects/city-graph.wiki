Является подклассом [FunctionalObject](FunctionalObject).

Все объекты городской среды, связанные с транспортной инфраструктурой

## Подклассы:
* AuxiliaryTrafficArea - Вспомогательная зона.
  * FillingStation - Заправочная станция.
    * PetrolFillingStation - Бензозаправочная станция.
    * AutogasFillingStation - Газозаправочная станция.
    * ChargingStation - Электрозаправка.
    *MetroEntranceHall - Наземный вестибюль станции метро.
  * Stop - Остановка общественного транспорта.
  * TrafficLight - Светофор.
* TransportationComplex - Транспортный комплекс
  * Road - Дорога.
  * Track - Дорожка.
  * Railway - железная дорога.
  * Pedestrian - Пешеходная зона.
  * Square - Площадь.
* TrafficArea - Проезжая часть.
  * Crosswalk - Пешеходный период.
* PublicVehicle - Пассажирское транспортное средство.