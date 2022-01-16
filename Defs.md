* Defs <details> <summary></summary> 
  * ThingDef <details> <summary></summary>  
    * defName  
    * label
    * description
    * thingClass <details> <summary></summary> 
      * Building_Grave
      * Building_Cooler
    * graphicData <details> <summary></summary>
       * texPath 
       * drawRotated
       * allowFlip
       * shadowData <details> <summary></summary> 
         * volume
       * damageData <details> <summary></summary> 
         * rectN
         * rectS
         * rectE
         * rectW
         * cornerTR
       * graphicClass <details> <summary></summary>
         * Graphic_Multi
         * Graphic_Single
       * drawSize
    * altitudeLayer <details> <summary></summary> 
      * Building
      * BuildingOnTop
      * Item
      * Pawn
      * Blueprint
    * passability <details> <summary></summary> 
      * Standable
      * Impassable
      * PassThroughOnly
    * constructEffect <details> <summary></summary> 
    * costList <details> <summary></summary> 
      * Steel
      * ComponentIndustrial
      * ComponentSpacer
    * rotatable 
    * pathCost
    * fillPercent
    * size
    * tickerType <details> <summary></summary> 
      * Normal
    * drawerType <details> <summary></summary> 
    * statBases <details> <summary></summary> 
      * MaxHitPoints
      * WorkToBuild
      * MaxHitPoints
      * Flammability
      * Mass
    * thingCategories <details> <summary></summary> 
      * BuildingsMisc
    * building <details> <summary></summary> 
      * isInert | Bool
      * isEdifice | Bool
      * ai_chillDestination | Bool
</details>



```xml
<Defs>
  <ThingDef ParentName="" Name="" Abstract="True">
  <defName></defName>
  <label></label>
  <description></description>
  <graphicData>
    <texPath></texPath>
  </graphicData>
  <uiIconPath></uiIconPath>
  <statBases>
    <WorkToBuild>INT</WorkToBuild>
    <Flammability>%</Flammability>
    <Beauty>INT</Beauty>
  </statBases>
  <altitudeLayer>FloorEmplacement</altitudeLayer>
  <building>
    <ai_neverTrashThis>true</ai_neverTrashThis>
  </building>
  <modExtensions>
    <li Class="UndergroundConduits.PowerConduit" />
  </modExtensions>
</ThingDef>
</Defs>
```
