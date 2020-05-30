Является подклассом [TrafficArea](TrafficArea).

## Атрибуты:

|Тип | Имя | Описание |
| ------------- | ------------- | ------------- |
| boolean| hasTactilePaving| Тактильное покрытие (для слабовидящих людей)|  
| boolean| hasButtonOperated| Может ли переход быть активирован кнопкой| 
| boolean| hasSlopedCurb| Есть ли пандус| 
| boolean| hasTrafficSignalsSound| Есть ли звуковые сигналы перехода|
| boolean| hasCrossingIsland| Есть ли островки безопасности|
| boolean| hasLit| Есть ли освещение|
| String| hasSurfaceType| Материал поверхности (asphalt, cobblestone, compacted, paved, paving_stones)|
| String| hasRailwayCrossing| Каким типом железной дороги пересекается пешеходный переход (crossing для обычной железной дороги, tram_crossing для трамваев)|
| String| hasKerb| Показывает разницу между пешеходным переходом и тротуаром (flush, lowered, raised)|
| String| hasTrafficSignals| Какой тип дорожных указателей есть у этого перехода (crossing, pedestrian_crossing, request_button, signal)|

## Проблемы

* Большинство полей не заполнены. 
* Не совсем понятно, что значат атрибуты crossing, highway и footway.