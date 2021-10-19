```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

	<!-- ========================== Composite Vest ========================== -->

  <ThingDef ParentName="ArmorMachineableBase">
    <defName>Apparel_Osprey</defName>
    <label>composite plate carrier</label>
    <description>A large vest with composite armor plates inserted in the chest and back, and multiple pouches for storing magazines/equipment. While quite effective at deflecting gunshots and stabbing attacks against the chest, it does nothing to protect the limbs.</description>
	<techLevel>Spacer</techLevel>
    <recipeMaker>
		<researchPrerequisite>CompositeArmour</researchPrerequisite>
		<unfinishedThingDef>UnfinishedTechArmor</unfinishedThingDef>
		<skillRequirements>
			<Crafting>7</Crafting>
		</skillRequirements>
    </recipeMaker>
    <graphicData>
		<texPath>Things/Pawn/Humanlike/Apparel/Osprey/Osprey</texPath>
		<graphicClass>Graphic_Single</graphicClass>
		<drawSize>1.00</drawSize>
    </graphicData>
    <thingCategories>
		<li>Apparel</li>
    </thingCategories>
    <statBases>
		<MaxHitPoints>280</MaxHitPoints>
		<WorkToMake>14000</WorkToMake>
		<Mass>12</Mass>
		<Flammability>0.6</Flammability>
		<StuffEffectMultiplierArmor>0.20</StuffEffectMultiplierArmor>
		<StuffEffectMultiplierInsulation_Cold>0.20</StuffEffectMultiplierInsulation_Cold>
		<StuffEffectMultiplierInsulation_Heat>0</StuffEffectMultiplierInsulation_Heat>
		<ArmorRating_Sharp>0.92</ArmorRating_Sharp>
		<ArmorRating_Blunt>0.40</ArmorRating_Blunt>
		<EquipDelay>7</EquipDelay>
    </statBases>
    <equippedStatOffsets>
		<CarryingCapacity>15</CarryingCapacity>
		<MoveSpeed>-0.12</MoveSpeed>
    </equippedStatOffsets>
    <costStuffCount>60</costStuffCount>
    <stuffCategories>
		<li>Fabric</li>
    </stuffCategories>
    <costList>
      <Steel>20</Steel>
      <Plasteel>40</Plasteel>
    </costList>
    <apparel>
      <bodyPartGroups>
        <li>Torso</li>
        <li>Neck</li>
        <li>Shoulders</li>
      </bodyPartGroups>
      <wornGraphicPath>Things/Pawn/Humanlike/Apparel/Osprey/Osprey</wornGraphicPath>
      <layers>
        <li>Middle</li>
        <li>Shell</li>
      </layers>
      <tags>
		<li>IndustrialMilitaryAdvanced</li>
      </tags>
      <defaultOutfitTags>
        <li>Soldier</li>
      </defaultOutfitTags>
    </apparel>
    <colorGenerator Class="ColorGenerator_Options">
      <options>
        <li>
          <weight>2</weight>
          <only>(0.5,0,0.04)</only>
        </li>
        <li>
          <weight>2</weight>
          <only>(0.98,0.99,0.99)</only>
        </li>
        <li>
          <weight>10</weight>
          <only>(0.88,0.78,0.66)</only>
        </li>
        <li>
          <weight>10</weight>
          <only>(0.46,0.58,0.46)</only>
        </li>
      </options>
    </colorGenerator>
  </ThingDef>

</Defs>
```