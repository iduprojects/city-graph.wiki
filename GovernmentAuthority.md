Является подклассом [Organization](Organization).

Класс отражает государственные организации - предприятия, которые целиком или частично контролируются государством, или же финансируются им и подотчётны ему.

## Подклассы:

* [StateOrganization](StateOrganization) - Бюджетное учреждение.
    * [University_Organization](University_Organization) - Администрация Университета.
    * [GUPREP](GUPREP) - ГУПРЭП (Государственное Унитарное Производственное Ремонтно-Эксплуатационное Предприятие).
  * [GovCorporation](GovCorporation) - Госкорпорация.
  * [KU_State](KU_State) - Казенное учреждение.
  * [GovernmentBody](GovernmentBody) - Орган власти.
    * [MunicipalGov](MunicipalGov) - Муниципальный орган власти.
      * [MunAdministration](MunAdministration) - Муниципальная администрация.
      * [MunDepSovet](MunDepSovet) - Совет муниципальных депутатов.
    * [RegionalGov](RegionalGov) - Региональный орган власти.
      * [RegionalAdministration](RegionalAdministration) - Администрация субъекта РФ.
      * [RegionalParliament](RegionalParliament) - Парламент субъекта РФ.
      * [RegionalMinistry](RegionalMinistry) - Региональный исполнительный орган власти. 
    * [FederalGov](FederalGov) - Федеральный орган власти.
      * [FederalGovernment](FederalGovernment) - Правительство РФ.
      * [FederalAgency](FederalAgency) - Федеральное агенство.
      * [FederalMinistry](FederalMinistry)- Федеральное министерство.
      * [President](President) - Президент.
        * [PresidentAdministration](PresidentAdministration)- Администрация Президента.
        * [PresidentHumanRightsSovet](PresidentHumanRightsSovet) - Совет по правам человека при президенте РФ.
  * [ProsecutorOffice](ProsecutorOffice) - Прокуратура.
  * [CentralBank](CentralBank) - Центральный банк.