Является подклассом [AreaObject](AreaObject).

## Подклассы:
* [AdministrativeUnit](AdministrativeUnit) - Административная единица
  * [Country](Country) - Страна (соответствует международной классификации ООН)
  * [Region](Region) - Регион (соответствует 1-му уровню классификатора ОКАТО)
     * [AutonomousOblast](AutonomousOblast) - Автономная область
     * [AutonomousOkrug](AutonomousOkrug) - Автономный округ
     * [FederalCity](FederalCity) - Город федерального значения
     * [Kray](Kray) - Край
     * [Oblast](Oblast) - Область
     * [Republic](Republic) - Республика
  * [District](District) - Район (соответствует 2-му или 3-му уровню классификатора ОКАТО)
     * [AutonomousOkrug_District](AutonomousOkrug_District) - Автономный округ
     * [Intracity_District](Intracity_District) - Внутригородские районы
     * [District_City](District_City) - Город районного значения
     * [Region_City](Region_City) - Город республиканского, краевого, областного подчинения
     * [Village](Village) - Посёлок городского типа районного подчинения
     * [Region_District](Region_District) - Район республики, края, области, автономной области, автономного округа
     * [VillageCouncil](VillageCouncil) - Сельсовет
  * [Municipality](Municipality) - Муниципальное образование (соответствует классификатору ОКТМО)
     * [AutonomousOkrugMunicipality](AutonomousOkrugMunicipality) - Автономный округ
     * [IntracityAreas](IntracityAreas) - Внутригородские территории
     * [IntracityMunicipality](IntracityMunicipality) - Внутригородские территории городов федерального значения
     * [UrbanSettlements](UrbanSettlements) - Городские поселения
     * [UrbanDistrict](UrbanDistrict) - Городской округ
     * [InterSettlementTerritory](InterSettlementTerritory) - Межселенная территория
     * [MunicipalOkrug](MunicipalOkrug) - Муниципальный округ
     * [MunicipalDistrict](MunicipalDistrict) - Муниципальный район
     * [RuralSettlements](RuralSettlements) - Сельские поселения
  * [FederalOkrug](FederalOkrug) - Федеральный округ
* [Land](Land) - Земельный участок
  * [CadastralParcel](CadastralParcel) - Кадастровый участок
* [Territory](Territory) - Территория
  * [Block](Block) - Квартал