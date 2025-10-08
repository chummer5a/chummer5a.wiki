













# Bonus Methods Documentation

> ?? **AUTO-GENERATED FILE**  
> This documentation is automatically generated from the bonus methods in `AddImprovementCollection` using reflection and custom attributes.  
> **Any manual changes to this file will be overwritten on the next build.**

## Overview

This document provides comprehensive documentation for all bonus methods available in Chummer5a. These methods are used to process bonus XML nodes and create appropriate improvements for characters.

## Table of Contents



- [Adept](#adept) (2 methods)

- [Armor](#armor) (1 methods)

- [Armor and Resistance](#armor-and-resistance) (8 methods)

- [Attribute](#attribute) (12 methods)

- [Bioware](#bioware) (2 methods)

- [Combat](#combat) (21 methods)

- [Condition](#condition) (1 methods)

- [Contact](#contact) (4 methods)

- [Cyberware](#cyberware) (13 methods)

- [Dealer Connection](#dealer-connection) (1 methods)

- [Essence](#essence) (7 methods)

- [Essence and Bioware](#essence-and-bioware) (6 methods)

- [Essence and Cyberware](#essence-and-cyberware) (4 methods)

- [Focus and Binding](#focus-and-binding) (2 methods)

- [Gear](#gear) (4 methods)

- [Genetech](#genetech) (2 methods)

- [Immunity](#immunity) (8 methods)

- [Income](#income) (1 methods)

- [Initiative](#initiative) (4 methods)

- [Interface](#interface) (2 methods)

- [Item](#item) (2 methods)

- [Language](#language) (1 methods)

- [Lifestyle](#lifestyle) (2 methods)

- [Limit](#limit) (4 methods)

- [Magic](#magic) (25 methods)

- [Magic and Spell](#magic-and-spell) (3 methods)

- [Martial Arts](#martial-arts) (1 methods)

- [Matrix](#matrix) (14 methods)

- [Movement](#movement) (3 methods)

- [Nuyen](#nuyen) (2 methods)

- [Other](#other) (6 methods)

- [Physical](#physical) (3 methods)

- [Power](#power) (4 methods)

- [Quality](#quality) (7 methods)

- [Recovery](#recovery) (2 methods)

- [Resistance](#resistance) (30 methods)

- [Selection](#selection) (24 methods)

- [Skill](#skill) (49 methods)

- [Skill Level](#skill-level) (4 methods)

- [Social](#social) (15 methods)

- [Software](#software) (2 methods)

- [Spirit](#spirit) (1 methods)

- [Text](#text) (2 methods)

- [Transhuman](#transhuman) (2 methods)

- [Unarmed](#unarmed) (2 methods)


- [Usage Guidelines](#usage-guidelines)
- [Adding Documentation](#adding-documentation)
- [Benefits](#benefits)



## Adept


### adeptpowerpoints



**Description:** Modifies adept power points.

**XML Element:** `adeptpowerpoints`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the adept power points value. Limitations: None.





**Tags:** adept, power, points





#### Example XML

```xml
<bonus><adeptpowerpoints>5</adeptpowerpoints></bonus>
```


---


### specificpower



**Description:** Modifies specific adept power.

**XML Element:** `specificpower`


**XML Attributes:** None



**XML Elements:** name (String) - The power name



**Notes:** bonusoverride (String) - Optional bonus override. The innertext of the node should be empty. Limitations: None.





**Tags:** adept, power, specific





#### Example XML

```xml
<bonus><specificpower><name>Improved Reflexes</name><bonusoverride>2</bonusoverride></specificpower></bonus>
```


---




## Armor


### armorencumbrancepenalty



**Description:** Modifies armor encumbrance penalty.

**XML Element:** `armorencumbrancepenalty`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the armor encumbrance penalty value. Limitations: None.





**Tags:** armor, encumbrance, penalty





#### Example XML

```xml
<bonus><armorencumbrancepenalty>-2</armorencumbrancepenalty></bonus>
```


---




## Armor and Resistance


### acidarmor



**Description:** Modifies acid armor resistance.

**XML Element:** `acidarmor`


**XML Attributes:** precedence (String) - Optional precedence for stacking. group (String) - Optional group for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the armor value. Limitations: None.





**Tags:** armor, resistance, acid





#### Example XML

```xml
<bonus><acidarmor precedence="1">3</acidarmor></bonus>
```


---


### armor



**Description:** Provides general armor protection.

**XML Element:** `armor`


**XML Attributes:** precedence (String) - Optional precedence for stacking. group (String) - Optional group for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the armor value. Limitations: None.





**Tags:** armor, protection





#### Example XML

```xml
<bonus><armor>3</armor></bonus>
```


---


### coldarmor



**Description:** Modifies cold armor resistance.

**XML Element:** `coldarmor`


**XML Attributes:** precedence (String) - Optional precedence for stacking. group (String) - Optional group for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the armor value. Limitations: None.





**Tags:** armor, resistance, cold





#### Example XML

```xml
<bonus><coldarmor precedence="1">3</coldarmor></bonus>
```


---


### electricityarmor



**Description:** Modifies electricity armor resistance.

**XML Element:** `electricityarmor`


**XML Attributes:** precedence (String) - Optional precedence for stacking. group (String) - Optional group for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the armor value. Limitations: None.





**Tags:** armor, resistance, electricity





#### Example XML

```xml
<bonus><electricityarmor precedence="1">3</electricityarmor></bonus>
```


---


### fallingarmor



**Description:** Modifies falling armor resistance.

**XML Element:** `fallingarmor`


**XML Attributes:** precedence (String) - Optional precedence for stacking. group (String) - Optional group for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the armor value. Limitations: None.





**Tags:** armor, resistance, falling





#### Example XML

```xml
<bonus><fallingarmor precedence="1">3</fallingarmor></bonus>
```


---


### firearmor



**Description:** Modifies fire armor resistance.

**XML Element:** `firearmor`


**XML Attributes:** precedence (String) - Optional precedence for stacking. group (String) - Optional group for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the armor value. Limitations: None.





**Tags:** armor, resistance, fire





#### Example XML

```xml
<bonus><firearmor precedence="1">3</firearmor></bonus>
```


---


### radiationresist



**Description:** Provides resistance against radiation damage.

**XML Element:** `radiationresist`






**Notes:** The resistance value is added to the character's radiation resistance.





**Tags:** resistance, radiation





#### Example XML

```xml
<bonus><radiationresist>3</radiationresist></bonus>
```


---


### sonicresist



**Description:** Provides resistance against sonic damage.

**XML Element:** `sonicresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the sonic resistance value. Limitations: None.





**Tags:** resistance, sonic





#### Example XML

```xml
<bonus><sonicresist>2</sonicresist></bonus>
```


---




## Attribute


### attributekarmacost



**Description:** Modifies the karma cost for attributes.

**XML Element:** `attributekarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the attribute



**Notes:** val (Integer) - The karma cost modifier. min (Integer) - Minimum attribute level. max (Integer) - Maximum attribute level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** attribute, karma, cost





#### Example XML

```xml
<bonus><attributekarmacost><name>BOD</name><val>-1</val><min>1</min><max>6</max></attributekarmacost></bonus>
```


---


### attributekarmacostmultiplier



**Description:** Modifies attribute karma cost multiplier.

**XML Element:** `attributekarmacostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Attribute name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** attribute, karma, cost, multiplier





#### Example XML

```xml
<bonus><attributekarmacostmultiplier><name>BOD</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></attributekarmacostmultiplier></bonus>
```


---


### attributelevel



**Description:** Adds a paid increase to an attribute.

**XML Element:** `attributelevel`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the attribute



**Notes:** val (Integer) - The number of levels to add (default 1). options (List) - Optional list of available attributes for selection. Limitations: None.





**Tags:** attribute, level, increase





#### Example XML

```xml
<bonus><attributelevel><name>BOD</name><val>2</val></attributelevel></bonus>
```


---


### attributemaxclamp



**Description:** Modifies attribute maximum clamp.

**XML Element:** `attributemaxclamp`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the clamp value. Limitations: None.





**Tags:** attribute, maximum, clamp, limit





#### Example XML

```xml
<bonus><attributemaxclamp>6</attributemaxclamp></bonus>
```


---


### attributepointcost



**Description:** Modifies the point cost for attributes.

**XML Element:** `attributepointcost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the attribute



**Notes:** val (Integer) - The point cost modifier. min (Integer) - Minimum attribute level. max (Integer) - Maximum attribute level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** attribute, point, cost





#### Example XML

```xml
<bonus><attributepointcost><name>BOD</name><val>-1</val><min>1</min><max>6</max></attributepointcost></bonus>
```


---


### attributepointcostmultiplier



**Description:** Modifies attribute point cost multiplier.

**XML Element:** `attributepointcostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Attribute name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** attribute, point, cost, multiplier





#### Example XML

```xml
<bonus><attributepointcostmultiplier><name>BOD</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></attributepointcostmultiplier></bonus>
```


---


### enableattribute



**Description:** Enables a previously disabled attribute.

**XML Element:** `enableattribute`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the attribute to enable (MAG, RES, DEP)



**Notes:** Limitations: None.





**Tags:** attribute, enable, magic





#### Example XML

```xml
<bonus><enableattribute><name>MAG</name></enableattribute></bonus>
```


---


### metageniclimit



**Description:** Modifies metagenic limit.

**XML Element:** `metageniclimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the limit value. Limitations: None.





**Tags:** metagenic, limit, attribute, metahuman





#### Example XML

```xml
<bonus><metageniclimit>2</metageniclimit></bonus>
```


---


### replaceattributes



**Description:** Replaces attributes.

**XML Element:** `replaceattributes`


**XML Attributes:** None



**XML Elements:** replaceattribute (String) - Individual attribute replacements



**Notes:** Multiple replaceattribute elements can be used. The innertext of the node should be empty. Limitations: None.





**Tags:** attribute, replace





#### Example XML

```xml
<bonus><replaceattributes><replaceattribute>BOD</replaceattribute><replaceattribute>AGI</replaceattribute></replaceattributes></bonus>
```


---


### specialattburnmultiplier



**Description:** Modifies special attribute burn modifiers that stack additively.

**XML Element:** `specialattburnmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the multiplier value. Limitations: None.





**Tags:** special, attribute, burn, multiplier, additive





#### Example XML

```xml
<bonus><specialattburnmultiplier>1.5</specialattburnmultiplier></bonus>
```


---


### specialatttotalburnmultiplier



**Description:** Modifies special attribute burn modifiers that stack multiplicatively.

**XML Element:** `specialatttotalburnmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the multiplier value. Limitations: None.





**Tags:** special, attribute, burn, multiplier, multiplicative





#### Example XML

```xml
<bonus><specialatttotalburnmultiplier>1.5</specialatttotalburnmultiplier></bonus>
```


---


### specificattribute



**Description:** Modifies a specific attribute.

**XML Element:** `specificattribute`


**XML Attributes:** None



**XML Elements:** name (String) - The attribute name



**Notes:** min (Integer) - Minimum value. val (Decimal) - Value modifier. max (Integer) - Maximum value. The innertext of the node should be empty. Limitations: None.





**Tags:** attribute, specific





#### Example XML

```xml
<bonus><specificattribute><name>BOD</name><min>1</min><val>2</val><max>6</max></specificattribute></bonus>
```


---




## Bioware


### disablebioware



**Description:** Disables bioware installation.

**XML Element:** `disablebioware`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or disable details. Limitations: None.





**Tags:** bioware, disable, restriction





#### Example XML

```xml
<bonus><disablebioware /></bonus>
```


---


### disablebiowaregrade



**Description:** Disables specific bioware grade.

**XML Element:** `disablebiowaregrade`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the grade name to disable. Limitations: None.





**Tags:** bioware, grade, disable, restriction





#### Example XML

```xml
<bonus><disablebiowaregrade>Standard</disablebiowaregrade></bonus>
```


---




## Combat


### damageresistance



**Description:** Modifies damage resistance.

**XML Element:** `damageresistance`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the damage resistance value. Limitations: None.





**Tags:** damage, resistance, combat





#### Example XML

```xml
<bonus><damageresistance>2</damageresistance></bonus>
```


---


### dodge



**Description:** Provides dodge dice bonuses.

**XML Element:** `dodge`


**XML Attributes:** precedence (String) - Optional precedence for stacking. group (String) - Optional group for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the dodge value. Limitations: None.





**Tags:** dodge, combat, defense





#### Example XML

```xml
<bonus><dodge>2</dodge></bonus>
```


---


### ignorecmpenaltyphysical



**Description:** Ignores physical condition monitor penalties.

**XML Element:** `ignorecmpenaltyphysical`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** ignore, physical, condition-monitor, penalty





#### Example XML

```xml
<bonus><ignorecmpenaltyphysical></ignorecmpenaltyphysical></bonus>
```


---


### ignorecmpenaltystun



**Description:** Ignores stun condition monitor penalties.

**XML Element:** `ignorecmpenaltystun`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** ignore, stun, condition-monitor, penalty





#### Example XML

```xml
<bonus><ignorecmpenaltystun></ignorecmpenaltystun></bonus>
```


---


### initiative



**Description:** Modifies the character's initiative score.

**XML Element:** `initiative`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the initiative bonus value. Limitations: None.





**Tags:** initiative, combat, turn order





#### Example XML

```xml
<bonus><initiative>2</initiative></bonus>
```


---


### initiativedice



**Description:** Modifies initiative dice.

**XML Element:** `initiativedice`


**XML Attributes:** precedence (String) - Optional precedence for stacking



**XML Elements:** None



**Notes:** The innertext of the node should be the initiative dice bonus. Limitations: Only the highest value applies.





**Tags:** initiative, dice, combat





#### Example XML

```xml
<bonus><initiativedice>1</initiativedice></bonus>
```


---


### initiativepass



**Description:** Modifies initiative dice (legacy method).

**XML Element:** `initiativepass`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the initiative dice bonus. Limitations: Legacy method, use initiativedice instead.





**Tags:** initiative, dice, legacy, combat





#### Example XML

```xml
<bonus><initiativepass>1</initiativepass></bonus>
```


---


### reach



**Description:** Provides reach bonuses for weapons.

**XML Element:** `reach`


**XML Attributes:** name (String) - Optional weapon name for specific weapon bonuses



**XML Elements:** None



**Notes:** The innertext of the node should be the reach value. Limitations: None.





**Tags:** reach, combat, weapon





#### Example XML

```xml
<bonus><reach name="Sword">1</reach></bonus>
```


---


### smartlink



**Description:** Provides smartlink bonus.

**XML Element:** `smartlink`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or smartlink details. Limitations: None.





**Tags:** smartlink, combat, weapon





#### Example XML

```xml
<bonus><smartlink /></bonus>
```


---


### surprise



**Description:** Modifies surprise threshold.

**XML Element:** `surprise`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the surprise threshold modifier. Limitations: None.





**Tags:** surprise, combat, threshold





#### Example XML

```xml
<bonus><surprise>2</surprise></bonus>
```


---


### throwrange



**Description:** Modifies throwing range bonuses.

**XML Element:** `throwrange`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the range bonus value. Limitations: None.





**Tags:** throwing, range, combat, weapon





#### Example XML

```xml
<bonus><throwrange>2</throwrange></bonus>
```


---


### throwrangestr



**Description:** Modifies throwing range bonuses based on strength.

**XML Element:** `throwrangestr`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the range bonus value. Limitations: None.





**Tags:** throwing, range, strength, combat





#### Example XML

```xml
<bonus><throwrangestr>2</throwrangestr></bonus>
```


---


### throwstr



**Description:** Modifies throwing strength bonuses.

**XML Element:** `throwstr`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the strength bonus value. Limitations: None.





**Tags:** throwing, strength, combat, weapon





#### Example XML

```xml
<bonus><throwstr>2</throwstr></bonus>
```


---


### unarmeddv



**Description:** Modifies unarmed damage value.

**XML Element:** `unarmeddv`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the damage value modifier. Limitations: None.





**Tags:** unarmed, damage, combat





#### Example XML

```xml
<bonus><unarmeddv>1</unarmeddv></bonus>
```


---


### unarmeddvphysical



**Description:** Modifies unarmed physical damage value.

**XML Element:** `unarmeddvphysical`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the physical damage value modifier. Limitations: None.





**Tags:** unarmed, damage, physical, combat





#### Example XML

```xml
<bonus><unarmeddvphysical>1</unarmeddvphysical></bonus>
```


---


### weaponaccuracy



**Description:** Modifies weapon accuracy.

**XML Element:** `weaponaccuracy`


**XML Attributes:** None



**XML Elements:** name (String) - Weapon name



**Notes:** value (Decimal) - Accuracy value. Limitations: None.





**Tags:** weapon, accuracy, combat, bonus





#### Example XML

```xml
<bonus><weaponaccuracy><name>Pistol</name><value>2</value></weaponaccuracy></bonus>
```


---


### weaponcategorydice



**Description:** Modifies weapon category dice pool.

**XML Element:** `weaponcategorydice`


**XML Attributes:** None



**XML Elements:** selectcategory (String) - Optional category selection



**Notes:** name (String) - The weapon category name. bonus (String) - The dice pool bonus. Limitations: None.





**Tags:** weapon, category, dice, combat





#### Example XML

```xml
<bonus><weaponcategorydice><name>Assault Rifles</name><bonus>2</bonus></weaponcategorydice></bonus>
```


---


### weaponcategorydv



**Description:** Modifies weapon category damage value.

**XML Element:** `weaponcategorydv`


**XML Attributes:** None



**XML Elements:** selectskill (String) - Optional skill selection



**Notes:** selectcategories (String) - Optional category selection. name (String) - The weapon category name. bonus (String) - The damage value bonus. Limitations: None.





**Tags:** weapon, category, damage, combat





#### Example XML

```xml
<bonus><weaponcategorydv><name>Assault Rifles</name><bonus>1</bonus></weaponcategorydv></bonus>
```


---


### weaponrangemodifier



**Description:** Modifies weapon range modifier.

**XML Element:** `weaponrangemodifier`


**XML Attributes:** None



**XML Elements:** name (String) - Weapon name



**Notes:** value (Decimal) - Range modifier value. Limitations: None.





**Tags:** weapon, range, modifier, combat, bonus





#### Example XML

```xml
<bonus><weaponrangemodifier><name>Pistol</name><value>2</value></weaponrangemodifier></bonus>
```


---


### weaponskillaccuracy



**Description:** Modifies weapon skill accuracy.

**XML Element:** `weaponskillaccuracy`


**XML Attributes:** None



**XML Elements:** name (String) - Weapon skill name



**Notes:** value (Decimal) - Accuracy value. Limitations: None.





**Tags:** weapon, skill, accuracy, combat, bonus





#### Example XML

```xml
<bonus><weaponskillaccuracy><name>Pistols</name><value>2</value></weaponskillaccuracy></bonus>
```


---


### weaponspecificdice



**Description:** Modifies specific weapon dice pool.

**XML Element:** `weaponspecificdice`


**XML Attributes:** type (String) - Optional weapon type filter



**XML Elements:** name (String) - The weapon name



**Notes:** value (String) - The dice pool bonus. Limitations: None.





**Tags:** weapon, specific, dice, combat





#### Example XML

```xml
<bonus><weaponspecificdice type="Assault Rifle"><name>AK-97</name><value>2</value></weaponspecificdice></bonus>
```


---




## Condition


### conditionmonitor



**Description:** Modifies condition monitors.

**XML Element:** `conditionmonitor`


**XML Attributes:** None



**XML Elements:** physical (Decimal) - Physical condition monitor modifier



**Notes:** stun (Decimal) - Stun condition monitor modifier. threshold (Decimal) - Condition monitor threshold modifier. The threshold element can have a precedence attribute. The innertext of the node should be empty. Limitations: None.





**Tags:** condition, monitor





#### Example XML

```xml
<bonus><conditionmonitor><physical>2</physical><stun>1</stun><threshold precedence="1">3</threshold></conditionmonitor></bonus>
```


---




## Contact


### addcontact



**Description:** Adds a contact to the character.

**XML Element:** `addcontact`


**XML Attributes:** None



**XML Elements:** loyalty (Integer) - The loyalty rating



**Notes:** connection (Integer) - The connection rating. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** contact, add





#### Example XML

```xml
<bonus><addcontact><loyalty>3</loyalty><connection>2</connection></addcontact></bonus>
```


---


### excon



**Description:** Provides ex-con contact.

**XML Element:** `excon`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or contact details. Limitations: None.





**Tags:** contact, ex-con, criminal





#### Example XML

```xml
<bonus><excon /></bonus>
```


---


### friendsinhighplaces



**Description:** Provides friends in high places contact.

**XML Element:** `friendsinhighplaces`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or contact details. Limitations: None.





**Tags:** contact, friends, high places





#### Example XML

```xml
<bonus><friendsinhighplaces /></bonus>
```


---


### mademan



**Description:** Provides made man contact.

**XML Element:** `mademan`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or contact details. Limitations: None.





**Tags:** contact, made man, criminal





#### Example XML

```xml
<bonus><mademan /></bonus>
```


---




## Cyberware


### adapsin



**Description:** Provides adapsin bonus.

**XML Element:** `adapsin`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or adapsin details. Limitations: None.





**Tags:** adapsin, cyberware, bonus





#### Example XML

```xml
<bonus><adapsin /></bonus>
```


---


### addlimb



**Description:** Adds a limb to the character.

**XML Element:** `addlimb`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** add, limb, cyberware, body





#### Example XML

```xml
<bonus><addlimb></addlimb></bonus>
```


---


### addware



**Description:** Adds a specific cyberware or bioware to the character.

**XML Element:** `addware`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** add, ware, cyberware, bioware, implant





#### Example XML

```xml
<bonus><addware></addware></bonus>
```


---


### biowaretotalessmultiplier



**Description:** Modifies bioware total essence cost multiplier.

**XML Element:** `biowaretotalessmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: None.





**Tags:** bioware, essence, multiplier, cyberware





#### Example XML

```xml
<bonus><biowaretotalessmultiplier>0.5</biowaretotalessmultiplier></bonus>
```


---


### disablecyberware



**Description:** Disables cyberware installation.

**XML Element:** `disablecyberware`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or disable details. Limitations: None.





**Tags:** cyberware, disable, restriction





#### Example XML

```xml
<bonus><disablecyberware /></bonus>
```


---


### disablecyberwaregrade



**Description:** Disables specific cyberware grade.

**XML Element:** `disablecyberwaregrade`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the grade name to disable. Limitations: None.





**Tags:** cyberware, grade, disable, restriction





#### Example XML

```xml
<bonus><disablecyberwaregrade>Standard</disablecyberwaregrade></bonus>
```


---


### enablecyberzombie



**Description:** Enables the convert to cyberzombie methods.

**XML Element:** `enablecyberzombie`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** enable, cyberzombie, cyberware, conversion





#### Example XML

```xml
<bonus><enablecyberzombie></enablecyberzombie></bonus>
```


---


### hardwires



**Description:** Adds hardwired skills to the character.

**XML Element:** `hardwires`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the name of the skill to hardwire. This opens a selection dialog if no skill is specified. Limitations: None.





**Tags:** hardwires, cyberware, skill





#### Example XML

```xml
<bonus><hardwires>Pistols</hardwires></bonus>
```


---


### reflexrecorderoptimization



**Description:** Enables reflex recorder optimization.

**XML Element:** `reflexrecorderoptimization`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty. Limitations: None.





**Tags:** reflex, recorder, optimization, cyberware





#### Example XML

```xml
<bonus><reflexrecorderoptimization /></bonus>
```


---


### skillsoftaccess



**Description:** Provides access to skillsofts.

**XML Element:** `skillsoftaccess`


**XML Attributes:** precedence (String) - Precedence value for the improvement



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** skillsoft, access, cyberware, skill





#### Example XML

```xml
<bonus><skillsoftaccess precedence="1"></skillsoftaccess></bonus>
```


---


### skillwire



**Description:** Modifies skillwire rating.

**XML Element:** `skillwire`


**XML Attributes:** precedence (String) - Sets the precedence for this bonus



**XML Elements:** None



**Notes:** The innertext of the node should be the skillwire rating value. Limitations: None.





**Tags:** skillwire, cyberware, rating





#### Example XML

```xml
<bonus><skillwire precedence="1">3</skillwire></bonus>
```


---


### softweave



**Description:** Provides softweave bonus.

**XML Element:** `softweave`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or softweave details. Limitations: None.





**Tags:** softweave, cyberware, bonus





#### Example XML

```xml
<bonus><softweave /></bonus>
```


---


### specialmodificationlimit



**Description:** Modifies special modification limit.

**XML Element:** `specialmodificationlimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the limit value. Limitations: None.





**Tags:** special, modification, limit, cyberware





#### Example XML

```xml
<bonus><specialmodificationlimit>2</specialmodificationlimit></bonus>
```


---




## Dealer Connection


### dealerconnection



**Description:** Provides access to dealer connections for purchasing restricted items.

**XML Element:** `dealerconnection`


**XML Attributes:** None



**XML Elements:** category (String) - The category of items the dealer can provide access to



**Notes:** Multiple category elements can be used. Limitations: None.





**Tags:** dealer, connection, restricted, purchase





#### Example XML

```xml
<bonus><dealerconnection><category>Weapons</category><category>Armor</category></dealerconnection></bonus>
```


---




## Essence


### cyborgessence



**Description:** Sets character's essence to 0.1 (cyborg status).

**XML Element:** `cyborgessence`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** cyborg, essence, cyberware, permanent





#### Example XML

```xml
<bonus><cyborgessence></cyborgessence></bonus>
```


---


### essencemax



**Description:** Modifies character's maximum essence value.

**XML Element:** `essencemax`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the maximum essence value. Limitations: None.





**Tags:** essence, maximum, cyberware, permanent





#### Example XML

```xml
<bonus><essencemax>6</essencemax></bonus>
```


---


### essencepenalty



**Description:** Modifies character's maximum essence value.

**XML Element:** `essencepenalty`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the essence penalty value. Limitations: None.





**Tags:** essence, penalty, maximum, cyberware





#### Example XML

```xml
<bonus><essencepenalty>-0.25</essencepenalty></bonus>
```


---


### essencepenaltydeponlyt100



**Description:** Modifies character's maximum essence value for DEP rating only (input value is 100x the actual value).

**XML Element:** `essencepenaltydeponlyt100`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the essence penalty value multiplied by 100. Limitations: None.





**Tags:** essence, penalty, maximum, depths, t100





#### Example XML

```xml
<bonus><essencepenaltydeponlyt100>25</essencepenaltydeponlyt100></bonus>
```


---


### essencepenaltymagonlyt100



**Description:** Modifies character's maximum essence value for MAG rating only (input value is 100x the actual value).

**XML Element:** `essencepenaltymagonlyt100`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the essence penalty value multiplied by 100. Limitations: None.





**Tags:** essence, penalty, maximum, magic, t100





#### Example XML

```xml
<bonus><essencepenaltymagonlyt100>25</essencepenaltymagonlyt100></bonus>
```


---


### essencepenaltyresonlyt100



**Description:** Modifies character's maximum essence value for RES rating only (input value is 100x the actual value).

**XML Element:** `essencepenaltyresonlyt100`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the essence penalty value multiplied by 100. Limitations: None.





**Tags:** essence, penalty, maximum, resonance, t100





#### Example XML

```xml
<bonus><essencepenaltyresonlyt100>25</essencepenaltyresonlyt100></bonus>
```


---


### essencepenaltyt100



**Description:** Modifies character's maximum essence value (input value is 100x the actual value).

**XML Element:** `essencepenaltyt100`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the essence penalty value multiplied by 100. Limitations: None.





**Tags:** essence, penalty, maximum, cyberware, t100





#### Example XML

```xml
<bonus><essencepenaltyt100>25</essencepenaltyt100></bonus>
```


---




## Essence and Bioware


### addesstophysicalcmrecovery



**Description:** Adds essence to physical condition monitor recovery.

**XML Element:** `addesstophysicalcmrecovery`






**Notes:** This adds essence to the character's physical condition monitor recovery.





**Tags:** essence, physical, cm, recovery





#### Example XML

```xml
<bonus><addesstophysicalcmrecovery>1</addesstophysicalcmrecovery></bonus>
```


---


### addesstostuncmrecovery



**Description:** Adds essence to stun condition monitor recovery.

**XML Element:** `addesstostuncmrecovery`






**Notes:** This adds essence to the character's stun condition monitor recovery.





**Tags:** essence, stun, cm, recovery





#### Example XML

```xml
<bonus><addesstostuncmrecovery>1</addesstostuncmrecovery></bonus>
```


---


### basicbiowareessmultiplier



**Description:** Multiplies basic bioware essence cost.

**XML Element:** `basicbiowareessmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: None.





**Tags:** bioware, essence, basic, multiplier





#### Example XML

```xml
<bonus><basicbiowareessmultiplier>2</basicbiowareessmultiplier></bonus>
```


---


### biowareessmultiplier



**Description:** Multiplies the essence cost of bioware.

**XML Element:** `biowareessmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: None.





**Tags:** bioware, essence, multiplier





#### Example XML

```xml
<bonus><biowareessmultiplier>2</biowareessmultiplier></bonus>
```


---


### biowareessmultipliernonretroactive



**Description:** Multiplies bioware essence cost (non-retroactive).

**XML Element:** `biowareessmultipliernonretroactive`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: Non-retroactive, only affects new installations.





**Tags:** bioware, essence, non-retroactive, multiplier





#### Example XML

```xml
<bonus><biowareessmultipliernonretroactive>2</biowareessmultipliernonretroactive></bonus>
```


---


### biowaretotalessmultipliernonretroactive



**Description:** Multiplies total bioware essence cost (non-retroactive).

**XML Element:** `biowaretotalessmultipliernonretroactive`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: Non-retroactive, only affects new installations.





**Tags:** bioware, essence, total, non-retroactive, multiplier





#### Example XML

```xml
<bonus><biowaretotalessmultipliernonretroactive>2</biowaretotalessmultipliernonretroactive></bonus>
```


---




## Essence and Cyberware


### cyberwareessmultiplier



**Description:** Multiplies cyberware essence cost.

**XML Element:** `cyberwareessmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: None.





**Tags:** cyberware, essence, multiplier





#### Example XML

```xml
<bonus><cyberwareessmultiplier>2</cyberwareessmultiplier></bonus>
```


---


### cyberwareessmultipliernonretroactive



**Description:** Multiplies cyberware essence cost (non-retroactive).

**XML Element:** `cyberwareessmultipliernonretroactive`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: Non-retroactive, only affects new installations.





**Tags:** cyberware, essence, non-retroactive, multiplier





#### Example XML

```xml
<bonus><cyberwareessmultipliernonretroactive>2</cyberwareessmultipliernonretroactive></bonus>
```


---


### cyberwaretotalessmultiplier



**Description:** Multiplies total cyberware essence cost.

**XML Element:** `cyberwaretotalessmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: None.





**Tags:** cyberware, essence, total, multiplier





#### Example XML

```xml
<bonus><cyberwaretotalessmultiplier>2</cyberwaretotalessmultiplier></bonus>
```


---


### cyberwaretotalessmultipliernonretroactive



**Description:** Multiplies total cyberware essence cost (non-retroactive).

**XML Element:** `cyberwaretotalessmultipliernonretroactive`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the multiplier value. Limitations: Non-retroactive, only affects new installations.





**Tags:** cyberware, essence, total, non-retroactive, multiplier





#### Example XML

```xml
<bonus><cyberwaretotalessmultipliernonretroactive>2</cyberwaretotalessmultipliernonretroactive></bonus>
```


---




## Focus and Binding


### focusbindingkarmacost



**Description:** Modifies the karma cost for focus binding.

**XML Element:** `focusbindingkarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the focus



**Notes:** val (Integer) - The karma cost modifier. extracontains (String) - Extra containment requirements. Limitations: None.





**Tags:** focus, binding, karma, cost





#### Example XML

```xml
<bonus><focusbindingkarmacost><name>Weapon Focus</name><val>-1</val><extracontains>Weapon</extracontains></focusbindingkarmacost></bonus>
```


---


### focusbindingkarmamultiplier



**Description:** Multiplies the karma cost for focus binding.

**XML Element:** `focusbindingkarmamultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the focus



**Notes:** val (Integer) - The multiplier value. extracontains (String) - Extra containment requirements. Limitations: None.





**Tags:** focus, binding, karma, multiplier





#### Example XML

```xml
<bonus><focusbindingkarmamultiplier><name>Weapon Focus</name><val>2</val><extracontains>Weapon</extracontains></focusbindingkarmamultiplier></bonus>
```


---




## Gear


### addgear



**Description:** Adds gear to the character.

**XML Element:** `addgear`


**XML Attributes:** None



**XML Elements:** children (String) - Child gear items



**Notes:** Multiple children elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** gear, add





#### Example XML

```xml
<bonus><addgear><children>Smartgun</children><children>Smartlink</children></addgear></bonus>
```


---


### addweapon



**Description:** Adds a weapon to the character.

**XML Element:** `addweapon`


**XML Attributes:** None



**XML Elements:** name (String) - The weapon name



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** weapon, add





#### Example XML

```xml
<bonus><addweapon><name>Colt America L36</name></addweapon></bonus>
```


---


### concealability



**Description:** Modifies concealability rating.

**XML Element:** `concealability`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the concealability value. Limitations: None.





**Tags:** concealability, gear, stealth, hiding





#### Example XML

```xml
<bonus><concealability>2</concealability></bonus>
```


---


### naturalweapon



**Description:** Adds a natural weapon to the character.

**XML Element:** `naturalweapon`


**XML Attributes:** None



**XML Elements:** name (String) - The weapon name



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** natural, weapon, add





#### Example XML

```xml
<bonus><naturalweapon><name>Claws</name></naturalweapon></bonus>
```


---




## Genetech


### genetechcostmultiplier



**Description:** Multiplies genetech cost.

**XML Element:** `genetechcostmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the cost multiplier value. Limitations: None.





**Tags:** genetech, cost, multiplier





#### Example XML

```xml
<bonus><genetechcostmultiplier>2</genetechcostmultiplier></bonus>
```


---


### genetechessmultiplier



**Description:** Multiplies genetech essence cost.

**XML Element:** `genetechessmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the essence cost multiplier value. Limitations: None.





**Tags:** genetech, essence, multiplier





#### Example XML

```xml
<bonus><genetechessmultiplier>2</genetechessmultiplier></bonus>
```


---




## Immunity


### pathogencontactimmune



**Description:** Provides immunity to contact-vector pathogens.

**XML Element:** `pathogencontactimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** pathogen, contact, immunity, disease





#### Example XML

```xml
<bonus><pathogencontactimmune></pathogencontactimmune></bonus>
```


---


### pathogeningestionimmune



**Description:** Provides immunity to ingestion-vector pathogens.

**XML Element:** `pathogeningestionimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** pathogen, ingestion, immunity, disease





#### Example XML

```xml
<bonus><pathogeningestionimmune></pathogeningestionimmune></bonus>
```


---


### pathogeninhalationimmune



**Description:** Provides immunity to inhalation-vector pathogens.

**XML Element:** `pathogeninhalationimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** pathogen, inhalation, immunity, disease





#### Example XML

```xml
<bonus><pathogeninhalationimmune></pathogeninhalationimmune></bonus>
```


---


### pathogeninjectionimmune



**Description:** Provides immunity to injection-vector pathogens.

**XML Element:** `pathogeninjectionimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** pathogen, injection, immunity, disease





#### Example XML

```xml
<bonus><pathogeninjectionimmune></pathogeninjectionimmune></bonus>
```


---


### toxincontactimmune



**Description:** Provides immunity to contact-vector toxins.

**XML Element:** `toxincontactimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** toxin, contact, immunity, poison





#### Example XML

```xml
<bonus><toxincontactimmune></toxincontactimmune></bonus>
```


---


### toxiningestionimmune



**Description:** Provides immunity to ingestion-vector toxins.

**XML Element:** `toxiningestionimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** toxin, ingestion, immunity, poison





#### Example XML

```xml
<bonus><toxiningestionimmune></toxiningestionimmune></bonus>
```


---


### toxininhalationimmune



**Description:** Provides immunity to inhalation-vector toxins.

**XML Element:** `toxininhalationimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** toxin, inhalation, immunity, poison





#### Example XML

```xml
<bonus><toxininhalationimmune></toxininhalationimmune></bonus>
```


---


### toxininjectionimmune



**Description:** Provides immunity to injection-vector toxins.

**XML Element:** `toxininjectionimmune`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** toxin, injection, immunity, poison





#### Example XML

```xml
<bonus><toxininjectionimmune></toxininjectionimmune></bonus>
```


---




## Income


### trustfund



**Description:** Provides trust fund income.

**XML Element:** `trustfund`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the trust fund amount. Limitations: None.





**Tags:** income, trust fund, money





#### Example XML

```xml
<bonus><trustfund>5000</trustfund></bonus>
```


---




## Initiative


### initiativediceadd



**Description:** Modifies initiative dice.

**XML Element:** `initiativediceadd`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the initiative dice value. Limitations: None.





**Tags:** initiative, dice





#### Example XML

```xml
<bonus><initiativediceadd>2</initiativediceadd></bonus>
```


---


### initiativepassadd



**Description:** Modifies initiative pass (legacy).

**XML Element:** `initiativepassadd`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the initiative pass value. This is a legacy method that calls initiativediceadd. Limitations: None.





**Tags:** initiative, pass, legacy





#### Example XML

```xml
<bonus><initiativepassadd>2</initiativepassadd></bonus>
```


---


### matrixinitiativediceadd



**Description:** Modifies matrix initiative dice.

**XML Element:** `matrixinitiativediceadd`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the matrix initiative dice value. Limitations: None.





**Tags:** matrix, initiative, dice





#### Example XML

```xml
<bonus><matrixinitiativediceadd>2</matrixinitiativediceadd></bonus>
```


---


### matrixinitiativepassadd



**Description:** Modifies matrix initiative pass (legacy).

**XML Element:** `matrixinitiativepassadd`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the matrix initiative pass value. This is a legacy method that calls matrixinitiativediceadd. Limitations: None.





**Tags:** matrix, initiative, pass, legacy





#### Example XML

```xml
<bonus><matrixinitiativepassadd>2</matrixinitiativepassadd></bonus>
```


---




## Interface


### disabletab



**Description:** Disables special tabs.

**XML Element:** `disabletab`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the tab to disable



**Notes:** Multiple name elements can be used. Limitations: None.





**Tags:** tab, interface, disable





#### Example XML

```xml
<bonus><disabletab><name>Spells</name><name>Spirits</name></disabletab></bonus>
```


---


### enabletab



**Description:** Enables special tabs.

**XML Element:** `enabletab`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the tab to enable



**Notes:** Multiple name elements can be used. Limitations: None.





**Tags:** tab, interface, enable





#### Example XML

```xml
<bonus><enabletab><name>Spells</name><name>Spirits</name></enabletab></bonus>
```


---




## Item


### availability



**Description:** Modifies item availability.

**XML Element:** `availability`


**XML Attributes:** id (String) - Optional item ID for specific items. condition (String) - Optional condition for the availability modifier



**XML Elements:** None



**Notes:** The innertext of the node should be the availability modifier. Limitations: None.





**Tags:** availability, item, restriction





#### Example XML

```xml
<bonus><availability id="weapon_123" condition="Combat">-2</availability></bonus>
```


---


### restrictedgear



**Description:** Provides restricted gear access.

**XML Element:** `restrictedgear`


**XML Attributes:** None



**XML Elements:** availability (String) - The availability rating



**Notes:** amount (String) - The number of items (default 1). Limitations: None.





**Tags:** restricted, gear, item





#### Example XML

```xml
<bonus><restrictedgear><availability>8</availability><amount>2</amount></restrictedgear></bonus>
```


---




## Language


### nativelanguagelimit



**Description:** Modifies native language limit.

**XML Element:** `nativelanguagelimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the language limit value. Limitations: None.





**Tags:** language, native, limit





#### Example XML

```xml
<bonus><nativelanguagelimit>2</nativelanguagelimit></bonus>
```


---




## Lifestyle


### basiclifestylecost



**Description:** Modifies basic lifestyle cost.

**XML Element:** `basiclifestylecost`


**XML Attributes:** lifestyle (String) - Optional lifestyle type for specific lifestyle modifiers. condition (String) - Optional condition for the cost modifier



**XML Elements:** None



**Notes:** The innertext of the node should be the cost modifier. Limitations: None.





**Tags:** lifestyle, cost, basic, modifier





#### Example XML

```xml
<bonus><basiclifestylecost lifestyle="Street" condition="Combat">-500</basiclifestylecost></bonus>
```


---


### lifestylecost



**Description:** Modifies lifestyle cost.

**XML Element:** `lifestylecost`


**XML Attributes:** lifestyle (String) - Optional lifestyle type for specific lifestyle modifiers. condition (String) - Optional condition for the cost modifier



**XML Elements:** None



**Notes:** The innertext of the node should be the cost modifier. Limitations: None.





**Tags:** lifestyle, cost, modifier





#### Example XML

```xml
<bonus><lifestylecost lifestyle="Street" condition="Combat">-1000</lifestylecost></bonus>
```


---




## Limit


### limitmodifier



**Description:** Modifies limit modifier.

**XML Element:** `limitmodifier`


**XML Attributes:** None



**XML Elements:** limit (String) - The limit type



**Notes:** value (Decimal) - The modifier value. condition (String) - Optional condition for application. The innertext of the node should be empty. Limitations: None.





**Tags:** limit, modifier





#### Example XML

```xml
<bonus><limitmodifier><limit>Physical</limit><value>2</value><condition>Combat</condition></limitmodifier></bonus>
```


---


### mentallimit



**Description:** Modifies mental limit.

**XML Element:** `mentallimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the mental limit modifier. Limitations: None.





**Tags:** mental, limit





#### Example XML

```xml
<bonus><mentallimit>2</mentallimit></bonus>
```


---


### physicallimit



**Description:** Modifies physical limit.

**XML Element:** `physicallimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the physical limit modifier. Limitations: None.





**Tags:** physical, limit





#### Example XML

```xml
<bonus><physicallimit>2</physicallimit></bonus>
```


---


### sociallimit



**Description:** Modifies social limit.

**XML Element:** `sociallimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the social limit modifier. Limitations: None.





**Tags:** social, limit





#### Example XML

```xml
<bonus><sociallimit>2</sociallimit></bonus>
```


---




## Magic


### allowspellcategory



**Description:** Allows specific spell categories.

**XML Element:** `allowspellcategory`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the spell category. Limitations: None.





**Tags:** allow, spell, category, magic





#### Example XML

```xml
<bonus><allowspellcategory>Combat</allowspellcategory></bonus>
```


---


### allowspellrange



**Description:** Allows specific spell ranges.

**XML Element:** `allowspellrange`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the spell range. Limitations: None.





**Tags:** allow, spell, range, magic





#### Example XML

```xml
<bonus><allowspellrange>Touch</allowspellrange></bonus>
```


---


### blockspelldescriptor



**Description:** Blocks spell descriptors.

**XML Element:** `blockspelldescriptor`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the spell descriptor. Limitations: None.





**Tags:** block, spell, descriptor, magic





#### Example XML

```xml
<bonus><blockspelldescriptor>Physical</blockspelldescriptor></bonus>
```


---


### complexformlimit



**Description:** Modifies complex form limit.

**XML Element:** `complexformlimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the limit value. Limitations: None.





**Tags:** complex-form, limit, technomancer, magic





#### Example XML

```xml
<bonus><complexformlimit>2</complexformlimit></bonus>
```


---


### drainvalue



**Description:** Modifies drain value for spells.

**XML Element:** `drainvalue`


**XML Attributes:** specific (String) - Specific spell or category name



**XML Elements:** None



**Notes:** The inner text of the node should be the drain value modifier. Limitations: None.





**Tags:** drain, value, magic, spell





#### Example XML

```xml
<bonus><drainvalue specific="Combat">-2</drainvalue></bonus>
```


---


### fadingvalue



**Description:** Modifies fading value for complex forms.

**XML Element:** `fadingvalue`


**XML Attributes:** specific (String) - Specific complex form or category name



**XML Elements:** None



**Notes:** The inner text of the node should be the fading value modifier. Limitations: None.





**Tags:** fading, value, complex-form, technomancer





#### Example XML

```xml
<bonus><fadingvalue specific="Detection">-2</fadingvalue></bonus>
```


---


### freespells



**Description:** Provides free spells based on attribute or skill rating.

**XML Element:** `freespells`


**XML Attributes:** limit (String) - Spell type limit. attribute (String) - Attribute name for free spells. skill (String) - Skill name for free spells



**XML Elements:** None



**Notes:** The inner text of the node should be the number of free spells. Limitations: None.





**Tags:** free, spells, magic, attribute, skill





#### Example XML

```xml
<bonus><freespells attribute="MAG" limit="Combat">2</freespells></bonus>
```


---


### limitspellcategory



**Description:** Limits spell categories.

**XML Element:** `limitspellcategory`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the spell category. Limitations: None.





**Tags:** limit, spell, category, magic





#### Example XML

```xml
<bonus><limitspellcategory>Combat</limitspellcategory></bonus>
```


---


### limitspelldescriptor



**Description:** Limits spell descriptors.

**XML Element:** `limitspelldescriptor`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the spell descriptor. Limitations: None.





**Tags:** limit, spell, descriptor, magic





#### Example XML

```xml
<bonus><limitspelldescriptor>Physical</limitspelldescriptor></bonus>
```


---


### limitspellrange



**Description:** Limits spell ranges.

**XML Element:** `limitspellrange`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the spell range. Limitations: None.





**Tags:** limit, spell, range, magic





#### Example XML

```xml
<bonus><limitspellrange>Touch</limitspellrange></bonus>
```


---


### metamagiclimit



**Description:** Modifies metamagic limit.

**XML Element:** `metamagiclimit`


**XML Attributes:** None



**XML Elements:** metamagic (String) - Metamagic name



**Notes:** The inner text of the node should be the limit value. Limitations: None.





**Tags:** metamagic, limit, magic, restriction





#### Example XML

```xml
<bonus><metamagiclimit><metamagic>Centering</metamagic>2</metamagiclimit></bonus>
```


---


### newspellkarmacost



**Description:** Modifies new spell karma cost.

**XML Element:** `newspellkarmacost`


**XML Attributes:** type (String) - Spell type. condition (String) - Condition for the cost



**XML Elements:** None



**Notes:** The inner text of the node should be the karma cost value. Limitations: None.





**Tags:** new, spell, karma, cost, magic





#### Example XML

```xml
<bonus><newspellkarmacost type="Combat" condition="Combat">5</newspellkarmacost></bonus>
```


---


### newspellkarmacostmultiplier



**Description:** Modifies new spell karma cost multiplier.

**XML Element:** `newspellkarmacostmultiplier`


**XML Attributes:** type (String) - Spell type. condition (String) - Condition for the multiplier



**XML Elements:** None



**Notes:** The inner text of the node should be the multiplier value. Limitations: None.





**Tags:** new, spell, karma, cost, multiplier, magic





#### Example XML

```xml
<bonus><newspellkarmacostmultiplier type="Combat" condition="Combat">1.5</newspellkarmacostmultiplier></bonus>
```


---


### penaltyfreesustain



**Description:** Provides penalty-free sustain.

**XML Element:** `penaltyfreesustain`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** penalty-free, sustain, magic, spell





#### Example XML

```xml
<bonus><penaltyfreesustain></penaltyfreesustain></bonus>
```


---


### quickeningmetamagic



**Description:** Provides quickening metamagic ability.

**XML Element:** `quickeningmetamagic`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** quickening, metamagic, magic, adept





#### Example XML

```xml
<bonus><quickeningmetamagic></quickeningmetamagic></bonus>
```


---


### selectmentorspirit



**Description:** Selects a mentor spirit.

**XML Element:** `selectmentorspirit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or mentor spirit details. Limitations: None.





**Tags:** mentor, spirit, magic





#### Example XML

```xml
<bonus><selectmentorspirit /></bonus>
```


---


### selectparagon



**Description:** Selects a paragon.

**XML Element:** `selectparagon`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or paragon details. Limitations: None.





**Tags:** paragon, magic





#### Example XML

```xml
<bonus><selectparagon /></bonus>
```


---


### spellcategory



**Description:** Modifies spell category bonuses.

**XML Element:** `spellcategory`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the bonus value. Limitations: None.





**Tags:** spell, category, magic, bonus





#### Example XML

```xml
<bonus><spellcategory>2</spellcategory></bonus>
```


---


### spellcategorydamage



**Description:** Modifies spell category damage bonuses.

**XML Element:** `spellcategorydamage`


**XML Attributes:** None



**XML Elements:** category (String) - Spell category name



**Notes:** val (Integer) - Damage bonus value. Limitations: None.





**Tags:** spell, category, damage, magic





#### Example XML

```xml
<bonus><spellcategorydamage><category>Combat</category><val>2</val></spellcategorydamage></bonus>
```


---


### spellcategorydicepool



**Description:** Modifies spell category dice pool bonuses.

**XML Element:** `spellcategorydicepool`


**XML Attributes:** None



**XML Elements:** name (String) - Spell category name



**Notes:** val (Integer) - Dice pool bonus value. Limitations: None.





**Tags:** spell, category, dice-pool, magic





#### Example XML

```xml
<bonus><spellcategorydicepool><name>Combat</name><val>2</val></spellcategorydicepool></bonus>
```


---


### spellcategorydrain



**Description:** Modifies spell category drain bonuses.

**XML Element:** `spellcategorydrain`


**XML Attributes:** None



**XML Elements:** category (String) - Spell category name



**Notes:** The inner text of the node should be the drain bonus value. Limitations: None.





**Tags:** spell, category, drain, magic





#### Example XML

```xml
<bonus><spellcategorydrain><category>Combat</category>-2</spellcategorydrain></bonus>
```


---


### spelldescriptordamage



**Description:** Modifies spell descriptor damage bonuses.

**XML Element:** `spelldescriptordamage`


**XML Attributes:** None



**XML Elements:** descriptor (String) - Spell descriptor name



**Notes:** val (Integer) - Damage bonus value. Limitations: None.





**Tags:** spell, descriptor, damage, magic





#### Example XML

```xml
<bonus><spelldescriptordamage><descriptor>Fire</descriptor><val>2</val></spelldescriptordamage></bonus>
```


---


### spelldescriptordrain



**Description:** Modifies spell descriptor drain bonuses.

**XML Element:** `spelldescriptordrain`


**XML Attributes:** None



**XML Elements:** descriptor (String) - Spell descriptor name



**Notes:** val (Integer) - Drain bonus value. Limitations: None.





**Tags:** spell, descriptor, drain, magic





#### Example XML

```xml
<bonus><spelldescriptordrain><descriptor>Fire</descriptor><val>-2</val></spelldescriptordrain></bonus>
```


---


### spelldicepool



**Description:** Modifies dice pool bonuses for specific spells.

**XML Element:** `spelldicepool`


**XML Attributes:** None



**XML Elements:** id (String) - Spell ID



**Notes:** name (String) - Spell name. val (Integer) - Dice pool bonus value. Limitations: None.





**Tags:** spell, dice-pool, magic, bonus





#### Example XML

```xml
<bonus><spelldicepool><name>Fireball</name><val>2</val></spelldicepool></bonus>
```


---


### spelllimit



**Description:** Modifies spell limit.

**XML Element:** `spelllimit`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the limit value. Limitations: None.





**Tags:** spell, limit, magic, mage





#### Example XML

```xml
<bonus><spelllimit>2</spelllimit></bonus>
```


---




## Magic and Spell


### addart



**Description:** Adds a new art to the character.

**XML Element:** `addart`


**XML Attributes:** forced (Boolean) - If present, bypasses requirements checking



**XML Elements:** None



**Notes:** The innertext of the node should be the name of the art. Limitations: None.





**Tags:** art, magic, add





#### Example XML

```xml
<bonus><addart>Enchanting</addart></bonus>
```


---


### addmetamagic



**Description:** Adds a new metamagic to the character.

**XML Element:** `addmetamagic`


**XML Attributes:** forced (Boolean) - If present, bypasses requirements checking. select (String) - Forces a specific selection for the metamagic



**XML Elements:** None



**Notes:** The innertext of the node should be the name of the metamagic. Limitations: None.





**Tags:** metamagic, magic, add





#### Example XML

```xml
<bonus><addmetamagic>Centering</addmetamagic></bonus>
```


---


### addspell



**Description:** Adds a Spell to the character. The character will still need to be magic-enabled in some way to allow access to the Spells and Spirits tab.

**XML Element:** `addspell`


**XML Attributes:** alchemical (Boolean) - If present, sets the spell's Alchemical state. extended (Boolean) - If present, sets the spell's Extended state. limited (Boolean) - If present, sets the spell's Limited state. barehandedadept (Boolean) - If present, sets the spell's BarehandedAdept property. usesunarmed (Boolean) - If present, sets the spell's UsesUnarmed property. This causes the spell's active skill to be calculated using the Unarmed Combat skill of the character instead of the Spellcasting skill



**XML Elements:** None



**Notes:** The innertext of the node should be the name of the spell. Limitations: None.





**Tags:** spell, magic, add, combat





#### Example XML

```xml
<bonus><addspell alchemical="True">Alter Ballistics</addspell></bonus>
```


---




## Martial Arts


### martialart



**Description:** Adds a martial art to the character.

**XML Element:** `martialart`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the martial art name. Limitations: None.





**Tags:** martial, art





#### Example XML

```xml
<bonus><martialart>Krav Maga</martialart></bonus>
```


---




## Matrix


### addcomplexform



**Description:** Adds a new complex form to the character.

**XML Element:** `addcomplexform`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the name of the complex form. Limitations: None.





**Tags:** complex, form, matrix, add





#### Example XML

```xml
<bonus><addcomplexform>Data Spike</addcomplexform></bonus>
```


---


### allowspritefettering



**Description:** Enables sprite fettering.

**XML Element:** `allowspritefettering`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** allow, sprite, fettering, matrix, spirit





#### Example XML

```xml
<bonus><allowspritefettering></allowspritefettering></bonus>
```


---


### cyberadeptdaemon



**Description:** Adds cyberadept daemon to the character.

**XML Element:** `cyberadeptdaemon`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** cyberadept, daemon, matrix, spirit





#### Example XML

```xml
<bonus><cyberadeptdaemon></cyberadeptdaemon></bonus>
```


---


### livingpersona



**Description:** Modifies living persona attributes.

**XML Element:** `livingpersona`


**XML Attributes:** None



**XML Elements:** devicerating (String) - Device rating modifier



**Notes:** programlimit (String) - Program limit modifier. attack (String) - Attack modifier. The innertext of the node should be empty. Limitations: None.





**Tags:** living, persona, matrix





#### Example XML

```xml
<bonus><livingpersona><devicerating>2</devicerating><programlimit>1</programlimit><attack>3</attack></livingpersona></bonus>
```


---


### matrixinitiative



**Description:** Modifies matrix initiative score.

**XML Element:** `matrixinitiative`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the matrix initiative bonus value. Limitations: None.





**Tags:** matrix, initiative, combat





#### Example XML

```xml
<bonus><matrixinitiative>2</matrixinitiative></bonus>
```


---


### matrixinitiativedice



**Description:** Modifies matrix initiative dice.

**XML Element:** `matrixinitiativedice`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the matrix initiative dice bonus. Limitations: None.





**Tags:** matrix, initiative, dice





#### Example XML

```xml
<bonus><matrixinitiativedice>1</matrixinitiativedice></bonus>
```


---


### matrixinitiativepass



**Description:** Modifies matrix initiative dice (legacy method).

**XML Element:** `matrixinitiativepass`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the matrix initiative dice bonus. Limitations: Legacy method, use matrixinitiativedice instead.





**Tags:** matrix, initiative, dice, legacy





#### Example XML

```xml
<bonus><matrixinitiativepass>1</matrixinitiativepass></bonus>
```


---


### newaiadvancedprogramkarmacost



**Description:** Modifies new AI advanced program karma cost.

**XML Element:** `newaiadvancedprogramkarmacost`


**XML Attributes:** type (String) - AI advanced program type. condition (String) - Condition for the cost



**XML Elements:** None



**Notes:** The inner text of the node should be the karma cost value. Limitations: None.





**Tags:** new, ai-advanced-program, karma, cost, matrix





#### Example XML

```xml
<bonus><newaiadvancedprogramkarmacost type="Attack" condition="Attack">5</newaiadvancedprogramkarmacost></bonus>
```


---


### newaiadvancedprogramkarmacostmultiplier



**Description:** Modifies new AI advanced program karma cost multiplier.

**XML Element:** `newaiadvancedprogramkarmacostmultiplier`


**XML Attributes:** type (String) - AI advanced program type. condition (String) - Condition for the multiplier



**XML Elements:** None



**Notes:** The inner text of the node should be the multiplier value. Limitations: None.





**Tags:** new, ai-advanced-program, karma, cost, multiplier, matrix





#### Example XML

```xml
<bonus><newaiadvancedprogramkarmacostmultiplier type="Attack" condition="Attack">1.5</newaiadvancedprogramkarmacostmultiplier></bonus>
```


---


### newaiprogramkarmacost



**Description:** Modifies new AI program karma cost.

**XML Element:** `newaiprogramkarmacost`


**XML Attributes:** type (String) - AI program type. condition (String) - Condition for the cost



**XML Elements:** None



**Notes:** The inner text of the node should be the karma cost value. Limitations: None.





**Tags:** new, ai-program, karma, cost, matrix





#### Example XML

```xml
<bonus><newaiprogramkarmacost type="Attack" condition="Attack">5</newaiprogramkarmacost></bonus>
```


---


### newaiprogramkarmacostmultiplier



**Description:** Modifies new AI program karma cost multiplier.

**XML Element:** `newaiprogramkarmacostmultiplier`


**XML Attributes:** type (String) - AI program type. condition (String) - Condition for the multiplier



**XML Elements:** None



**Notes:** The inner text of the node should be the multiplier value. Limitations: None.





**Tags:** new, ai-program, karma, cost, multiplier, matrix





#### Example XML

```xml
<bonus><newaiprogramkarmacostmultiplier type="Attack" condition="Attack">1.5</newaiprogramkarmacostmultiplier></bonus>
```


---


### newcomplexformkarmacost



**Description:** Modifies new complex form karma cost.

**XML Element:** `newcomplexformkarmacost`


**XML Attributes:** type (String) - Complex form type. condition (String) - Condition for the cost



**XML Elements:** None



**Notes:** The inner text of the node should be the karma cost value. Limitations: None.





**Tags:** new, complex-form, karma, cost, matrix





#### Example XML

```xml
<bonus><newcomplexformkarmacost type="Attack" condition="Attack">5</newcomplexformkarmacost></bonus>
```


---


### newcomplexformkarmacostmultiplier



**Description:** Modifies new complex form karma cost multiplier.

**XML Element:** `newcomplexformkarmacostmultiplier`


**XML Attributes:** type (String) - Complex form type. condition (String) - Condition for the multiplier



**XML Elements:** None



**Notes:** The inner text of the node should be the multiplier value. Limitations: None.





**Tags:** new, complex-form, karma, cost, multiplier, matrix





#### Example XML

```xml
<bonus><newcomplexformkarmacostmultiplier type="Attack" condition="Attack">1.5</newcomplexformkarmacostmultiplier></bonus>
```


---


### overclocker



**Description:** Provides overclocker status.

**XML Element:** `overclocker`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or overclocker details. Limitations: None.





**Tags:** overclocker, matrix, reputation





#### Example XML

```xml
<bonus><overclocker /></bonus>
```


---




## Movement


### runmultiplier



**Description:** Modifies run speed multiplier.

**XML Element:** `runmultiplier`


**XML Attributes:** None



**XML Elements:** category (String) - The movement category



**Notes:** val (String) - The multiplier value. percent (String) - The percentage multiplier. Limitations: None.





**Tags:** run, multiplier, movement





#### Example XML

```xml
<bonus><runmultiplier><category>Ground</category><val>1.5</val></runmultiplier></bonus>
```


---


### sprintbonus



**Description:** Modifies sprint distance bonus.

**XML Element:** `sprintbonus`


**XML Attributes:** None



**XML Elements:** category (String) - The movement category



**Notes:** val (String) - The bonus value. percent (String) - The percentage bonus. Limitations: None.





**Tags:** sprint, bonus, movement





#### Example XML

```xml
<bonus><sprintbonus><category>Ground</category><val>2</val></sprintbonus></bonus>
```


---


### walkmultiplier



**Description:** Modifies walk speed multiplier.

**XML Element:** `walkmultiplier`


**XML Attributes:** None



**XML Elements:** category (String) - The movement category



**Notes:** val (String) - The multiplier value. percent (String) - The percentage multiplier. Limitations: None.





**Tags:** walk, multiplier, movement





#### Example XML

```xml
<bonus><walkmultiplier><category>Ground</category><val>1.5</val></walkmultiplier></bonus>
```


---




## Nuyen


### nuyenamt



**Description:** Modifies nuyen amount.

**XML Element:** `nuyenamt`


**XML Attributes:** condition (String) - Optional condition for application



**XML Elements:** None



**Notes:** The innertext of the node should be the nuyen amount value. Limitations: None.





**Tags:** nuyen, amount





#### Example XML

```xml
<bonus><nuyenamt condition="Combat">5000</nuyenamt></bonus>
```


---


### nuyenmaxbp



**Description:** Modifies maximum nuyen BP.

**XML Element:** `nuyenmaxbp`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the maximum nuyen BP value. Limitations: None.





**Tags:** nuyen, max, bp





#### Example XML

```xml
<bonus><nuyenmaxbp>10</nuyenmaxbp></bonus>
```


---




## Other


### actiondicepool



**Description:** No description available (method lacks BonusMethodAttribute)

**XML Element:** `actiondicepool`

**Notes:** No documentation available. This method lacks BonusMethodAttribute documentation.



#### Example XML

```xml
<bonus>
  <actiondicepool />
</bonus>
```


---


### addspirit



**Description:** No description available (method lacks BonusMethodAttribute)

**XML Element:** `addspirit`

**Notes:** No documentation available. This method lacks BonusMethodAttribute documentation.



#### Example XML

```xml
<bonus>
  <addspirit />
</bonus>
```


---


### addsprite



**Description:** No description available (method lacks BonusMethodAttribute)

**XML Element:** `addsprite`

**Notes:** No documentation available. This method lacks BonusMethodAttribute documentation.



#### Example XML

```xml
<bonus>
  <addsprite />
</bonus>
```


---


### limitspiritcategory



**Description:** No description available (method lacks BonusMethodAttribute)

**XML Element:** `limitspiritcategory`

**Notes:** No documentation available. This method lacks BonusMethodAttribute documentation.



#### Example XML

```xml
<bonus>
  <limitspiritcategory />
</bonus>
```


---


### movementreplace



**Description:** No description available (method lacks BonusMethodAttribute)

**XML Element:** `movementreplace`

**Notes:** No documentation available. This method lacks BonusMethodAttribute documentation.



#### Example XML

```xml
<bonus>
  <movementreplace />
</bonus>
```


---


### replaceskillspell



**Description:** No description available (method lacks BonusMethodAttribute)

**XML Element:** `replaceskillspell`

**Notes:** No documentation available. This method lacks BonusMethodAttribute documentation.



#### Example XML

```xml
<bonus>
  <replaceskillspell />
</bonus>
```


---




## Physical


### fatigueresist



**Description:** Modifies Fatigue Resistance.

**XML Element:** `fatigueresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the Fatigue Resistance bonus value. Limitations: None.





**Tags:** fatigue, resistance, physical





#### Example XML

```xml
<bonus><fatigueresist>2</fatigueresist></bonus>
```


---


### liftandcarry



**Description:** Modifies Lift and Carry capacity.

**XML Element:** `liftandcarry`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the Lift and Carry capacity bonus value. Limitations: None.





**Tags:** lift, carry, physical, capacity





#### Example XML

```xml
<bonus><liftandcarry>50</liftandcarry></bonus>
```


---


### memory



**Description:** Modifies Memory capacity.

**XML Element:** `memory`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the Memory capacity bonus value. Limitations: None.





**Tags:** memory, physical, capacity





#### Example XML

```xml
<bonus><memory>2</memory></bonus>
```


---




## Power


### allowcritterpowercategory



**Description:** Allows critter power category.

**XML Element:** `allowcritterpowercategory`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the power category name. Limitations: None.





**Tags:** allow, critter, power, category, creature





#### Example XML

```xml
<bonus><allowcritterpowercategory>Combat</allowcritterpowercategory></bonus>
```


---


### critterpowerlevels



**Description:** Modifies critter power levels.

**XML Element:** `critterpowerlevels`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the power level value. Limitations: None.





**Tags:** critter, power, level, creature





#### Example XML

```xml
<bonus><critterpowerlevels>2</critterpowerlevels></bonus>
```


---


### critterpowers



**Description:** Adds critter powers to the character.

**XML Element:** `critterpowers`


**XML Attributes:** None



**XML Elements:** power (String) - Power name, rating (Integer) - Power rating



**Notes:** Limitations: None.





**Tags:** critter, power, add, creature





#### Example XML

```xml
<bonus><critterpowers><power rating="2">Enhanced Senses</power></critterpowers></bonus>
```


---


### limitcritterpowercategory



**Description:** Limits critter power category.

**XML Element:** `limitcritterpowercategory`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the power category name. Limitations: None.





**Tags:** limit, critter, power, category, creature





#### Example XML

```xml
<bonus><limitcritterpowercategory>Combat</limitcritterpowercategory></bonus>
```


---




## Quality


### addqualities



**Description:** Adds qualities to the character.

**XML Element:** `addqualities`


**XML Attributes:** None



**XML Elements:** addquality (String) - Quality name



**Notes:** Limitations: None.





**Tags:** add, quality, trait, character





#### Example XML

```xml
<bonus><addqualities><addquality>Ambidextrous</addquality></addqualities></bonus>
```


---


### ambidextrous



**Description:** Provides ambidextrous quality.

**XML Element:** `ambidextrous`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or quality details. Limitations: None.





**Tags:** quality, ambidextrous, combat





#### Example XML

```xml
<bonus><ambidextrous /></bonus>
```


---


### disablequality



**Description:** Disables a quality.

**XML Element:** `disablequality`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the quality name. Limitations: None.





**Tags:** disable, quality, trait, restriction





#### Example XML

```xml
<bonus><disablequality>Ambidextrous</disablequality></bonus>
```


---


### freenegativequalities



**Description:** Provides free negative qualities to the character.

**XML Element:** `freenegativequalities`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the number of free negative qualities. Limitations: None.





**Tags:** quality, free, negative





#### Example XML

```xml
<bonus><freenegativequalities>2</freenegativequalities></bonus>
```


---


### freepositivequalities



**Description:** Provides free positive qualities to the character.

**XML Element:** `freepositivequalities`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the number of free positive qualities. Limitations: None.





**Tags:** quality, free, positive





#### Example XML

```xml
<bonus><freepositivequalities>1</freepositivequalities></bonus>
```


---


### freequality



**Description:** Provides a free quality to the character.

**XML Element:** `freequality`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the name of the quality. Limitations: None.





**Tags:** quality, free, grant





#### Example XML

```xml
<bonus><freequality>Ambidextrous</freequality></bonus>
```


---


### qualitylevel



**Description:** Modifies quality level.

**XML Element:** `qualitylevel`


**XML Attributes:** group (String) - The quality group name



**XML Elements:** None



**Notes:** The innertext of the node should be the level value. Limitations: None.





**Tags:** quality, level, group





#### Example XML

```xml
<bonus><qualitylevel group="SINner">2</qualitylevel></bonus>
```


---




## Recovery


### physicalcmrecovery



**Description:** Modifies recovery dice for physical condition monitor damage.

**XML Element:** `physicalcmrecovery`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the recovery dice value. Limitations: None.





**Tags:** recovery, physical, condition-monitor, healing





#### Example XML

```xml
<bonus><physicalcmrecovery>2</physicalcmrecovery></bonus>
```


---


### stuncmrecovery



**Description:** Modifies recovery dice for stun condition monitor damage.

**XML Element:** `stuncmrecovery`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the recovery dice value. Limitations: None.





**Tags:** recovery, stun, condition-monitor, healing





#### Example XML

```xml
<bonus><stuncmrecovery>2</stuncmrecovery></bonus>
```


---




## Resistance


### decreaseagiresist



**Description:** Decreases agility resistance.

**XML Element:** `decreaseagiresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** agility, resistance, decrease





#### Example XML

```xml
<bonus><decreaseagiresist>-1</decreaseagiresist></bonus>
```


---


### decreasebodresist



**Description:** Decreases body resistance.

**XML Element:** `decreasebodresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** body, resistance, decrease





#### Example XML

```xml
<bonus><decreasebodresist>-1</decreasebodresist></bonus>
```


---


### decreasecharesist



**Description:** Decreases charisma resistance.

**XML Element:** `decreasecharesist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** charisma, resistance, decrease





#### Example XML

```xml
<bonus><decreasecharesist>-1</decreasecharesist></bonus>
```


---


### decreaseintresist



**Description:** Decreases intuition resistance.

**XML Element:** `decreaseintresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** intuition, resistance, decrease





#### Example XML

```xml
<bonus><decreaseintresist>-1</decreaseintresist></bonus>
```


---


### decreaselogresist



**Description:** Decreases logic resistance.

**XML Element:** `decreaselogresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** logic, resistance, decrease





#### Example XML

```xml
<bonus><decreaselogresist>-1</decreaselogresist></bonus>
```


---


### decreaserearesist



**Description:** Decreases reaction resistance.

**XML Element:** `decreaserearesist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** reaction, resistance, decrease





#### Example XML

```xml
<bonus><decreaserearesist>-1</decreaserearesist></bonus>
```


---


### decreasestrresist



**Description:** Decreases strength resistance.

**XML Element:** `decreasestrresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** strength, resistance, decrease





#### Example XML

```xml
<bonus><decreasestrresist>-1</decreasestrresist></bonus>
```


---


### decreasewilresist



**Description:** Decreases willpower resistance.

**XML Element:** `decreasewilresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance decrease value. Limitations: None.





**Tags:** willpower, resistance, decrease





#### Example XML

```xml
<bonus><decreasewilresist>-1</decreasewilresist></bonus>
```


---


### detectionspellresist



**Description:** Modifies detection spell resistance.

**XML Element:** `detectionspellresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** detection, spell, resistance





#### Example XML

```xml
<bonus><detectionspellresist>2</detectionspellresist></bonus>
```


---


### directmanaspellresist



**Description:** Modifies direct mana spell resistance.

**XML Element:** `directmanaspellresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** direct, mana, spell, resistance





#### Example XML

```xml
<bonus><directmanaspellresist>2</directmanaspellresist></bonus>
```


---


### directphysicalspellresist



**Description:** Modifies direct physical spell resistance.

**XML Element:** `directphysicalspellresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** direct, physical, spell, resistance





#### Example XML

```xml
<bonus><directphysicalspellresist>2</directphysicalspellresist></bonus>
```


---


### drainresist



**Description:** Modifies drain resistance.

**XML Element:** `drainresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** drain, resistance, magic, spell





#### Example XML

```xml
<bonus><drainresist>2</drainresist></bonus>
```


---


### fadingresist



**Description:** Modifies fading resistance for complex forms.

**XML Element:** `fadingresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** fading, resistance, complex-form, technomancer





#### Example XML

```xml
<bonus><fadingresist>2</fadingresist></bonus>
```


---


### manaillusionresist



**Description:** Modifies mana illusion resistance.

**XML Element:** `manaillusionresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** mana, illusion, resistance





#### Example XML

```xml
<bonus><manaillusionresist>2</manaillusionresist></bonus>
```


---


### mentalmanipulationresist



**Description:** Modifies mental manipulation resistance.

**XML Element:** `mentalmanipulationresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** mental, manipulation, resistance





#### Example XML

```xml
<bonus><mentalmanipulationresist>2</mentalmanipulationresist></bonus>
```


---


### pathogencontactresist



**Description:** Modifies contact-vector pathogen resistance.

**XML Element:** `pathogencontactresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** pathogen, contact, resistance, disease





#### Example XML

```xml
<bonus><pathogencontactresist>2</pathogencontactresist></bonus>
```


---


### pathogeningestionresist



**Description:** Modifies ingestion-vector pathogen resistance.

**XML Element:** `pathogeningestionresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** pathogen, ingestion, resistance, disease





#### Example XML

```xml
<bonus><pathogeningestionresist>2</pathogeningestionresist></bonus>
```


---


### pathogeninhalationresist



**Description:** Modifies inhalation-vector pathogen resistance.

**XML Element:** `pathogeninhalationresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** pathogen, inhalation, resistance, disease





#### Example XML

```xml
<bonus><pathogeninhalationresist>2</pathogeninhalationresist></bonus>
```


---


### pathogeninjectionresist



**Description:** Modifies injection-vector pathogen resistance.

**XML Element:** `pathogeninjectionresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** pathogen, injection, resistance, disease





#### Example XML

```xml
<bonus><pathogeninjectionresist>2</pathogeninjectionresist></bonus>
```


---


### physicalillusionresist



**Description:** Modifies physical illusion resistance.

**XML Element:** `physicalillusionresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** physical, illusion, resistance





#### Example XML

```xml
<bonus><physicalillusionresist>2</physicalillusionresist></bonus>
```


---


### physicalmanipulationresist



**Description:** Modifies physical manipulation resistance.

**XML Element:** `physicalmanipulationresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** physical, manipulation, resistance





#### Example XML

```xml
<bonus><physicalmanipulationresist>2</physicalmanipulationresist></bonus>
```


---


### physiologicaladdictionalreadyaddicted



**Description:** Modifies physiological addiction resistance for already addicted characters.

**XML Element:** `physiologicaladdictionalreadyaddicted`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** addiction, physiological, resistance, already-addicted





#### Example XML

```xml
<bonus><physiologicaladdictionalreadyaddicted>2</physiologicaladdictionalreadyaddicted></bonus>
```


---


### physiologicaladdictionfirsttime



**Description:** Modifies physiological addiction resistance for first-time addiction attempts.

**XML Element:** `physiologicaladdictionfirsttime`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** addiction, physiological, resistance, first-time





#### Example XML

```xml
<bonus><physiologicaladdictionfirsttime>2</physiologicaladdictionfirsttime></bonus>
```


---


### psychologicaladdictionalreadyaddicted



**Description:** Modifies psychological addiction resistance for already addicted characters.

**XML Element:** `psychologicaladdictionalreadyaddicted`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** addiction, psychological, resistance, already-addicted





#### Example XML

```xml
<bonus><psychologicaladdictionalreadyaddicted>2</psychologicaladdictionalreadyaddicted></bonus>
```


---


### psychologicaladdictionfirsttime



**Description:** Modifies psychological addiction resistance for first-time addiction attempts.

**XML Element:** `psychologicaladdictionfirsttime`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** addiction, psychological, resistance, first-time





#### Example XML

```xml
<bonus><psychologicaladdictionfirsttime>2</psychologicaladdictionfirsttime></bonus>
```


---


### spellresistance



**Description:** Modifies spell resistance.

**XML Element:** `spellresistance`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the resistance value. Limitations: None.





**Tags:** spell, resistance, magic





#### Example XML

```xml
<bonus><spellresistance>2</spellresistance></bonus>
```


---


### toxincontactresist



**Description:** Modifies contact-vector toxin resistance.

**XML Element:** `toxincontactresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** toxin, contact, resistance, poison





#### Example XML

```xml
<bonus><toxincontactresist>2</toxincontactresist></bonus>
```


---


### toxiningestionresist



**Description:** Modifies ingestion-vector toxin resistance.

**XML Element:** `toxiningestionresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** toxin, ingestion, resistance, poison





#### Example XML

```xml
<bonus><toxiningestionresist>2</toxiningestionresist></bonus>
```


---


### toxininhalationresist



**Description:** Modifies inhalation-vector toxin resistance.

**XML Element:** `toxininhalationresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** toxin, inhalation, resistance, poison





#### Example XML

```xml
<bonus><toxininhalationresist>2</toxininhalationresist></bonus>
```


---


### toxininjectionresist



**Description:** Modifies injection-vector toxin resistance.

**XML Element:** `toxininjectionresist`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the resistance value. Limitations: None.





**Tags:** toxin, injection, resistance, poison





#### Example XML

```xml
<bonus><toxininjectionresist>2</toxininjectionresist></bonus>
```


---




## Selection


### optionalpowers



**Description:** Allows selection of optional powers.

**XML Element:** `optionalpowers`


**XML Attributes:** count (Integer) - Number of powers to select



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** select, optional, power, adept





#### Example XML

```xml
<bonus><optionalpowers count="2"></optionalpowers></bonus>
```


---


### selectaiprogram



**Description:** Selects an AI program.

**XML Element:** `selectaiprogram`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** ai, program, selection, matrix





#### Example XML

```xml
<bonus><selectaiprogram /></bonus>
```


---


### selectarmor



**Description:** Allows selection of armor for custom fit stacking.

**XML Element:** `selectarmor`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** select, armor, custom-fit, stack





#### Example XML

```xml
<bonus><selectarmor></selectarmor></bonus>
```


---


### selectart



**Description:** Selects magical arts.

**XML Element:** `selectart`


**XML Attributes:** None



**XML Elements:** art (String) - Available arts for selection



**Notes:** Multiple art elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** art, selection, magic





#### Example XML

```xml
<bonus><selectart><art>Enchanting</art><art>Alchemy</art></selectart></bonus>
```


---


### selectattribute



**Description:** Selects a single attribute.

**XML Element:** `selectattribute`


**XML Attributes:** None



**XML Elements:** attribute (String) - Available attributes for selection



**Notes:** Multiple attribute elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** attribute, selection, single





#### Example XML

```xml
<bonus><selectattribute><attribute>BOD</attribute><attribute>AGI</attribute></selectattribute></bonus>
```


---


### selectattributes



**Description:** Selects multiple attributes.

**XML Element:** `selectattributes`


**XML Attributes:** None



**XML Elements:** selectattribute (String) - Individual attribute selections



**Notes:** Multiple selectattribute elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** attributes, selection, multiple





#### Example XML

```xml
<bonus><selectattributes><selectattribute>BOD</selectattribute><selectattribute>AGI</selectattribute></selectattributes></bonus>
```


---


### selectcomplexform



**Description:** Selects a complex form.

**XML Element:** `selectcomplexform`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** complex, form, selection, matrix





#### Example XML

```xml
<bonus><selectcomplexform /></bonus>
```


---


### selectcontact



**Description:** Selects a contact.

**XML Element:** `selectcontact`


**XML Attributes:** None



**XML Elements:** type (String) - Contact type filter (all, connection, loyalty)



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** contact, selection





#### Example XML

```xml
<bonus><selectcontact><type>all</type></selectcontact></bonus>
```


---


### selectcyberware



**Description:** Allows selection of a specific piece of cyberware.

**XML Element:** `selectcyberware`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** select, cyberware, implant, cyber





#### Example XML

```xml
<bonus><selectcyberware></selectcyberware></bonus>
```


---


### selectecho



**Description:** Selects echoes.

**XML Element:** `selectecho`


**XML Attributes:** None



**XML Elements:** echo (String) - Available echoes for selection



**Notes:** Multiple echo elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** echo, selection, transhuman





#### Example XML

```xml
<bonus><selectecho><echo>Echo: Echo</echo><echo>Echo: Echo</echo></selectecho></bonus>
```


---


### selectexpertise



**Description:** Allows selection of expertise.

**XML Element:** `selectexpertise`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** select, expertise, skill, specialization





#### Example XML

```xml
<bonus><selectexpertise></selectexpertise></bonus>
```


---


### selectinherentaiprogram



**Description:** Selects an inherent AI program.

**XML Element:** `selectinherentaiprogram`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** ai, program, inherent, selection, matrix





#### Example XML

```xml
<bonus><selectinherentaiprogram /></bonus>
```


---


### selectlimit



**Description:** Selects a limit type.

**XML Element:** `selectlimit`


**XML Attributes:** None



**XML Elements:** limit (String) - Available limit types for selection



**Notes:** Multiple limit elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** limit, selection





#### Example XML

```xml
<bonus><selectlimit><limit>Physical</limit><limit>Mental</limit></selectlimit></bonus>
```


---


### selectmetamagic



**Description:** Selects metamagic techniques.

**XML Element:** `selectmetamagic`


**XML Attributes:** None



**XML Elements:** metamagic (String) - Available metamagic techniques for selection



**Notes:** Multiple metamagic elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** metamagic, selection, magic





#### Example XML

```xml
<bonus><selectmetamagic><metamagic>Centering</metamagic><metamagic>Flexible Signature</metamagic></selectmetamagic></bonus>
```


---


### selectpowers



**Description:** Selects adept powers.

**XML Element:** `selectpowers`


**XML Attributes:** None



**XML Elements:** selectpower (String) - Individual power selections



**Notes:** Multiple selectpower elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** powers, adept, selection





#### Example XML

```xml
<bonus><selectpowers><selectpower>Improved Reflexes</selectpower><selectpower>Killing Hands</selectpower></selectpowers></bonus>
```


---


### selectquality



**Description:** Allows selection of a quality.

**XML Element:** `selectquality`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** select, quality, trait, character





#### Example XML

```xml
<bonus><selectquality></selectquality></bonus>
```


---


### selectrestricted



**Description:** Selects restricted items for fake licenses.

**XML Element:** `selectrestricted`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** restricted, selection, fake, license





#### Example XML

```xml
<bonus><selectrestricted /></bonus>
```


---


### selectside



**Description:** Selects a side (positive/negative).

**XML Element:** `selectside`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** side, selection, positive, negative





#### Example XML

```xml
<bonus><selectside /></bonus>
```


---


### selectskill



**Description:** Selects a skill.

**XML Element:** `selectskill`


**XML Attributes:** None



**XML Elements:** applytorating (Boolean) - Whether to apply to skill rating



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** skill, selection





#### Example XML

```xml
<bonus><selectskill><applytorating>true</applytorating></selectskill></bonus>
```


---


### selectskillgroup



**Description:** Selects a skill group.

**XML Element:** `selectskillgroup`


**XML Attributes:** excludecategory (String) - Optional category to exclude from selection



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** skill, group, selection





#### Example XML

```xml
<bonus><selectskillgroup excludecategory="Combat" /></bonus>
```


---


### selectspell



**Description:** Selects a spell.

**XML Element:** `selectspell`


**XML Attributes:** category (String) - Optional spell category filter, ignorerequirements (Boolean) - If true, ignores spell requirements



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** spell, selection, magic





#### Example XML

```xml
<bonus><selectspell category="Combat" /></bonus>
```


---


### selectsprite



**Description:** Allows selection of a sprite.

**XML Element:** `selectsprite`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** select, sprite, technomancer, spirit





#### Example XML

```xml
<bonus><selectsprite></selectsprite></bonus>
```


---


### selecttradition



**Description:** Selects a magical tradition.

**XML Element:** `selecttradition`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** tradition, selection, magic





#### Example XML

```xml
<bonus><selecttradition /></bonus>
```


---


### selectweapon



**Description:** Allows selection of a weapon (custom entry for things like Spare Clip).

**XML Element:** `selectweapon`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** select, weapon, custom, spare-clip





#### Example XML

```xml
<bonus><selectweapon></selectweapon></bonus>
```


---




## Skill


### activeskillkarmacost



**Description:** Modifies the karma cost for active skills.

**XML Element:** `activeskillkarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the skill



**Notes:** val (Integer) - The karma cost modifier. min (Integer) - Minimum skill level. max (Integer) - Maximum skill level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** skill, karma, cost, active





#### Example XML

```xml
<bonus><activeskillkarmacost><name>Firearms</name><val>-1</val><min>1</min><max>6</max><condition>Combat</condition></activeskillkarmacost></bonus>
```


---


### activeskillkarmacostmultiplier



**Description:** Multiplies the karma cost for active skills.

**XML Element:** `activeskillkarmacostmultiplier`






**Notes:** This multiplies the karma cost for purchasing active skills.





**Tags:** skill, karma, multiplier, active





#### Example XML

```xml
<bonus><activeskillkarmacostmultiplier><name>Firearms</name><val>2</val><min>1</min><max>6</max><condition>Combat</condition></activeskillkarmacostmultiplier></bonus>
```


---


### activeskillpointcost



**Description:** Modifies the point cost for active skills.

**XML Element:** `activeskillpointcost`






**Notes:** This can reduce or increase the point cost for purchasing active skills.





**Tags:** skill, points, cost, active





#### Example XML

```xml
<bonus><activeskillpointcost><name>Firearms</name><val>-1</val><min>1</min><max>6</max><condition>Combat</condition></activeskillpointcost></bonus>
```


---


### activeskillpointcostmultiplier



**Description:** Modifies active skill point cost multiplier.

**XML Element:** `activeskillpointcostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Active skill name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** active, skill, point, cost, multiplier





#### Example XML

```xml
<bonus><activeskillpointcostmultiplier><name>Blades</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></activeskillpointcostmultiplier></bonus>
```


---


### addskillspecialization



**Description:** Adds skill specializations to the character.

**XML Element:** `addskillspecialization`


**XML Attributes:** None



**XML Elements:** skill (String) - Skill name



**Notes:** The inner text of the node should be the specialization name. Limitations: None.





**Tags:** add, skill, specialization, expertise





#### Example XML

```xml
<bonus><addskillspecialization><skill>Blades</skill>Blades (Swords)</addskillspecialization></bonus>
```


---


### addskillspecializationoption



**Description:** Adds skill specialization options to the character.

**XML Element:** `addskillspecializationoption`


**XML Attributes:** None



**XML Elements:** skills/skill (String) - Skill names



**Notes:** The inner text of the node should be the specialization option name. Limitations: None.





**Tags:** add, skill, specialization, option, expertise





#### Example XML

```xml
<bonus><addskillspecializationoption><skills><skill>Blades</skill></skills>Blades (Swords)</addskillspecializationoption></bonus>
```


---


### allowskilldefaulting



**Description:** Allows skill defaulting.

**XML Element:** `allowskilldefaulting`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill name. Limitations: None.





**Tags:** skill, defaulting, allow





#### Example XML

```xml
<bonus><allowskilldefaulting>Pistols</allowskilldefaulting></bonus>
```


---


### blockskillcategorydefaulting



**Description:** Blocks skill category defaulting.

**XML Element:** `blockskillcategorydefaulting`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill category name. Limitations: None.





**Tags:** skill, category, defaulting, block





#### Example XML

```xml
<bonus><blockskillcategorydefaulting>Combat</blockskillcategorydefaulting></bonus>
```


---


### blockskillcategoryspecializations



**Description:** Blocks skill category specializations.

**XML Element:** `blockskillcategoryspecializations`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the skill category name. Limitations: None.





**Tags:** block, skill, category, specialization, restriction





#### Example XML

```xml
<bonus><blockskillcategoryspecializations>Combat</blockskillcategoryspecializations></bonus>
```


---


### blockskilldefaulting



**Description:** Blocks skill defaulting.

**XML Element:** `blockskilldefaulting`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill name. Limitations: None.





**Tags:** skill, defaulting, block





#### Example XML

```xml
<bonus><blockskilldefaulting>Pistols</blockskilldefaulting></bonus>
```


---


### blockskillgroupdefaulting



**Description:** Blocks skill group defaulting.

**XML Element:** `blockskillgroupdefaulting`


**XML Attributes:** excludecategory (String) - Optional category to exclude from selection



**XML Elements:** None



**Notes:** The innertext of the node should be the skill group name. Limitations: None.





**Tags:** skill, group, defaulting, block





#### Example XML

```xml
<bonus><blockskillgroupdefaulting excludecategory="Combat">Firearms</blockskillgroupdefaulting></bonus>
```


---


### blockskillspecializations



**Description:** Blocks skill specializations.

**XML Element:** `blockskillspecializations`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the skill name. Limitations: None.





**Tags:** block, skill, specialization, restriction





#### Example XML

```xml
<bonus><blockskillspecializations>Blades</blockskillspecializations></bonus>
```


---


### cyberseeker



**Description:** Modifies cyber seeker attribute.

**XML Element:** `cyberseeker`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the attribute name (BOD, AGI, REA, STR, CHA, INT, LOG, WIL, EDG, or BOX). Limitations: None.





**Tags:** cyber, seeker, attribute





#### Example XML

```xml
<bonus><cyberseeker>AGI</cyberseeker></bonus>
```


---


### knowledgeskillkarmacost



**Description:** Modifies the karma cost for knowledge skills.

**XML Element:** `knowledgeskillkarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the skill



**Notes:** val (Integer) - The karma cost modifier. min (Integer) - Minimum skill level. max (Integer) - Maximum skill level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** skill, knowledge, karma, cost





#### Example XML

```xml
<bonus><knowledgeskillkarmacost><name>Art</name><val>-1</val><min>1</min><max>6</max></knowledgeskillkarmacost></bonus>
```


---


### knowledgeskillkarmacostmin



**Description:** Modifies the minimum karma cost for knowledge skills.

**XML Element:** `knowledgeskillkarmacostmin`


**XML Attributes:** None



**XML Elements:** val (Integer) - The minimum karma cost value



**Notes:** min (Integer) - Minimum skill level. max (Integer) - Maximum skill level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** skill, knowledge, karma, cost, minimum





#### Example XML

```xml
<bonus><knowledgeskillkarmacostmin><val>1</val><min>1</min><max>6</max></knowledgeskillkarmacostmin></bonus>
```


---


### knowledgeskillkarmacostmultiplier



**Description:** Modifies knowledge skill karma cost multiplier.

**XML Element:** `knowledgeskillkarmacostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Knowledge skill name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** knowledge, skill, karma, cost, multiplier





#### Example XML

```xml
<bonus><knowledgeskillkarmacostmultiplier><name>Academic</name><val>1.5</val><min>1</min><max>3</max><condition>Academic</condition></knowledgeskillkarmacostmultiplier></bonus>
```


---


### knowledgeskillpointcost



**Description:** Modifies knowledge skill point cost.

**XML Element:** `knowledgeskillpointcost`


**XML Attributes:** None



**XML Elements:** name (String) - Knowledge skill name



**Notes:** val (Decimal) - Point cost value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the cost. Limitations: None.





**Tags:** knowledge, skill, point, cost





#### Example XML

```xml
<bonus><knowledgeskillpointcost><name>Academic</name><val>2</val><min>1</min><max>5</max><condition>Academic</condition></knowledgeskillpointcost></bonus>
```


---


### knowledgeskillpointcostmultiplier



**Description:** Modifies knowledge skill point cost multiplier.

**XML Element:** `knowledgeskillpointcostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Knowledge skill name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** knowledge, skill, point, cost, multiplier





#### Example XML

```xml
<bonus><knowledgeskillpointcostmultiplier><name>Academic</name><val>1.5</val><min>1</min><max>3</max><condition>Academic</condition></knowledgeskillpointcostmultiplier></bonus>
```


---


### removeskillcategorydefaultpenalty



**Description:** Removes skill category default penalty.

**XML Element:** `removeskillcategorydefaultpenalty`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill category name. Limitations: None.





**Tags:** skill, category, default, penalty, remove





#### Example XML

```xml
<bonus><removeskillcategorydefaultpenalty>Combat</removeskillcategorydefaultpenalty></bonus>
```


---


### removeskilldefaultpenalty



**Description:** Removes skill default penalty.

**XML Element:** `removeskilldefaultpenalty`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill name. Limitations: None.





**Tags:** skill, default, penalty, remove





#### Example XML

```xml
<bonus><removeskilldefaultpenalty>Pistols</removeskilldefaultpenalty></bonus>
```


---


### removeskillgroupdefaultpenalty



**Description:** Removes skill group default penalty.

**XML Element:** `removeskillgroupdefaultpenalty`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill group name. Limitations: None.





**Tags:** skill, group, default, penalty, remove





#### Example XML

```xml
<bonus><removeskillgroupdefaultpenalty>Firearms</removeskillgroupdefaultpenalty></bonus>
```


---


### skillarticulation



**Description:** Modifies skill articulation.

**XML Element:** `skillarticulation`


**XML Attributes:** None



**XML Elements:** bonus (String) - The bonus value



**Notes:** The innertext of the node should be empty. Limitations: None.





**Tags:** skill, articulation, enhanced





#### Example XML

```xml
<bonus><skillarticulation><bonus>2</bonus></skillarticulation></bonus>
```


---


### skillattribute



**Description:** Modifies skill attribute.

**XML Element:** `skillattribute`


**XML Attributes:** precedence (String) - Optional precedence for stacking



**XML Elements:** name (String) - The skill name



**Notes:** The innertext of the node should be the bonus value. Limitations: None.





**Tags:** skill, attribute





#### Example XML

```xml
<bonus><skillattribute precedence="1"><name>Pistols</name>2</skillattribute></bonus>
```


---


### skillcategory



**Description:** Modifies skill category.

**XML Element:** `skillcategory`


**XML Attributes:** None



**XML Elements:** name (String) - The skill category name



**Notes:** applytorating (Boolean) - Whether to apply to skill rating. exclude (String) - Skills to exclude. condition (String) - Condition for application. The innertext of the node should be the bonus value. Limitations: None.





**Tags:** skill, category





#### Example XML

```xml
<bonus><skillcategory><name>Combat</name><applytorating>true</applytorating><exclude>Pistols</exclude><condition>Combat</condition>2</skillcategory></bonus>
```


---


### skillcategorykarmacost



**Description:** Modifies the karma cost for skill categories.

**XML Element:** `skillcategorykarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the skill category



**Notes:** val (Integer) - The karma cost modifier. min (Integer) - Minimum skill level. max (Integer) - Maximum skill level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** skill, category, karma, cost





#### Example XML

```xml
<bonus><skillcategorykarmacost><name>Combat</name><val>-1</val><min>1</min><max>6</max></skillcategorykarmacost></bonus>
```


---


### skillcategorykarmacostmultiplier



**Description:** Modifies skill category karma cost multiplier.

**XML Element:** `skillcategorykarmacostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Skill category name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** skill, category, karma, cost, multiplier





#### Example XML

```xml
<bonus><skillcategorykarmacostmultiplier><name>Combat</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></skillcategorykarmacostmultiplier></bonus>
```


---


### skillcategorypointcost



**Description:** Modifies skill category point cost.

**XML Element:** `skillcategorypointcost`


**XML Attributes:** None



**XML Elements:** name (String) - Skill category name



**Notes:** val (Decimal) - Point cost value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the cost. Limitations: None.





**Tags:** skill, category, point, cost





#### Example XML

```xml
<bonus><skillcategorypointcost><name>Combat</name><val>2</val><min>1</min><max>5</max><condition>Combat</condition></skillcategorypointcost></bonus>
```


---


### skillcategorypointcostmultiplier



**Description:** Modifies skill category point cost multiplier.

**XML Element:** `skillcategorypointcostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Skill category name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** skill, category, point, cost, multiplier





#### Example XML

```xml
<bonus><skillcategorypointcostmultiplier><name>Combat</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></skillcategorypointcostmultiplier></bonus>
```


---


### skillcategoryspecializationkarmacost



**Description:** Modifies the karma cost for skill specializations in a category.

**XML Element:** `skillcategoryspecializationkarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the skill category



**Notes:** val (Integer) - The karma cost modifier. min (Integer) - Minimum skill level. max (Integer) - Maximum skill level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** skill, category, specialization, karma, cost





#### Example XML

```xml
<bonus><skillcategoryspecializationkarmacost><name>Combat</name><val>-1</val><min>1</min><max>6</max></skillcategoryspecializationkarmacost></bonus>
```


---


### skillcategoryspecializationkarmacostmultiplier



**Description:** Modifies skill category specialization karma cost multiplier.

**XML Element:** `skillcategoryspecializationkarmacostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Skill category name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** skill, category, specialization, karma, cost, multiplier





#### Example XML

```xml
<bonus><skillcategoryspecializationkarmacostmultiplier><name>Combat</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></skillcategoryspecializationkarmacostmultiplier></bonus>
```


---


### skilldisable



**Description:** Disables a specific skill.

**XML Element:** `skilldisable`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill name. Limitations: None.





**Tags:** skill, disable





#### Example XML

```xml
<bonus><skilldisable>Pistols</skilldisable></bonus>
```


---


### skillenablemovement



**Description:** Enables movement-related skills.

**XML Element:** `skillenablemovement`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill name. Limitations: None.





**Tags:** skill, enable, movement





#### Example XML

```xml
<bonus><skillenablemovement>Running</skillenablemovement></bonus>
```


---


### skillgroup



**Description:** Modifies skill group.

**XML Element:** `skillgroup`


**XML Attributes:** None



**XML Elements:** name (String) - The skill group name



**Notes:** applytorating (Boolean) - Whether to apply to skill rating. exclude (String) - Skills to exclude. condition (String) - Condition for application. The innertext of the node should be the bonus value. Limitations: None.





**Tags:** skill, group





#### Example XML

```xml
<bonus><skillgroup><name>Firearms</name><applytorating>true</applytorating><exclude>Pistols</exclude><condition>Combat</condition>2</skillgroup></bonus>
```


---


### skillgroupcategorydisable



**Description:** Disables a skill group category.

**XML Element:** `skillgroupcategorydisable`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill group category name. Limitations: None.





**Tags:** skill, group, category, disable





#### Example XML

```xml
<bonus><skillgroupcategorydisable>Combat</skillgroupcategorydisable></bonus>
```


---


### skillgroupcategorykarmacost



**Description:** Modifies the karma cost for skill group categories.

**XML Element:** `skillgroupcategorykarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the skill group category



**Notes:** val (Integer) - The karma cost modifier. min (Integer) - Minimum skill level. max (Integer) - Maximum skill level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** skill, group, category, karma, cost





#### Example XML

```xml
<bonus><skillgroupcategorykarmacost><name>Combat</name><val>-1</val><min>1</min><max>6</max></skillgroupcategorykarmacost></bonus>
```


---


### skillgroupcategorykarmacostmultiplier



**Description:** Modifies skill group category karma cost multiplier.

**XML Element:** `skillgroupcategorykarmacostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Skill group category name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** skill, group, category, karma, cost, multiplier





#### Example XML

```xml
<bonus><skillgroupcategorykarmacostmultiplier><name>Combat</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></skillgroupcategorykarmacostmultiplier></bonus>
```


---


### skillgroupcategorypointcost



**Description:** Modifies skill group category point cost.

**XML Element:** `skillgroupcategorypointcost`


**XML Attributes:** None



**XML Elements:** name (String) - Skill group category name



**Notes:** val (Decimal) - Point cost value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the cost. Limitations: None.





**Tags:** skill, group, category, point, cost





#### Example XML

```xml
<bonus><skillgroupcategorypointcost><name>Combat</name><val>2</val><min>1</min><max>5</max><condition>Combat</condition></skillgroupcategorypointcost></bonus>
```


---


### skillgroupcategorypointcostmultiplier



**Description:** Modifies skill group category point cost multiplier.

**XML Element:** `skillgroupcategorypointcostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Skill group category name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** skill, group, category, point, cost, multiplier





#### Example XML

```xml
<bonus><skillgroupcategorypointcostmultiplier><name>Combat</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></skillgroupcategorypointcostmultiplier></bonus>
```


---


### skillgroupdisable



**Description:** Disables a skill group.

**XML Element:** `skillgroupdisable`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the skill group name. Limitations: None.





**Tags:** skill, group, disable





#### Example XML

```xml
<bonus><skillgroupdisable>Firearms</skillgroupdisable></bonus>
```


---


### skillgroupdisablechoice



**Description:** Allows the user to choose a skill group to disable.

**XML Element:** `skillgroupdisablechoice`


**XML Attributes:** None



**XML Elements:** skillgroup (String) - Optional list of skill groups to choose from



**Notes:** If not provided, all skill groups are available for selection. Limitations: None.





**Tags:** skill, group, disable, choice, selection





#### Example XML

```xml
<bonus><skillgroupdisablechoice><skillgroup>Firearms</skillgroup><skillgroup>Close Combat</skillgroup></skillgroupdisablechoice></bonus>
```


---


### skillgroupkarmacost



**Description:** Modifies the karma cost for skill groups.

**XML Element:** `skillgroupkarmacost`


**XML Attributes:** None



**XML Elements:** name (String) - The name of the skill group



**Notes:** val (Integer) - The karma cost modifier. min (Integer) - Minimum skill level. max (Integer) - Maximum skill level. condition (String) - Condition for the modifier. Limitations: None.





**Tags:** skill, group, karma, cost





#### Example XML

```xml
<bonus><skillgroupkarmacost><name>Firearms</name><val>-1</val><min>1</min><max>6</max></skillgroupkarmacost></bonus>
```


---


### skillgroupkarmacostmultiplier



**Description:** Modifies skill group karma cost multiplier.

**XML Element:** `skillgroupkarmacostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Skill group name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** skill, group, karma, cost, multiplier





#### Example XML

```xml
<bonus><skillgroupkarmacostmultiplier><name>Firearms</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></skillgroupkarmacostmultiplier></bonus>
```


---


### skillgrouppointcost



**Description:** Modifies skill group point cost.

**XML Element:** `skillgrouppointcost`


**XML Attributes:** None



**XML Elements:** name (String) - Skill group name



**Notes:** val (Decimal) - Point cost value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the cost. Limitations: None.





**Tags:** skill, group, point, cost





#### Example XML

```xml
<bonus><skillgrouppointcost><name>Firearms</name><val>2</val><min>1</min><max>5</max><condition>Combat</condition></skillgrouppointcost></bonus>
```


---


### skillgrouppointcostmultiplier



**Description:** Modifies skill group point cost multiplier.

**XML Element:** `skillgrouppointcostmultiplier`


**XML Attributes:** None



**XML Elements:** name (String) - Skill group name



**Notes:** val (Decimal) - Multiplier value. min (Integer) - Minimum value. max (Integer) - Maximum value. condition (String) - Condition for the multiplier. Limitations: None.





**Tags:** skill, group, point, cost, multiplier





#### Example XML

```xml
<bonus><skillgrouppointcostmultiplier><name>Firearms</name><val>1.5</val><min>1</min><max>3</max><condition>Combat</condition></skillgrouppointcostmultiplier></bonus>
```


---


### skilllinkedattribute



**Description:** Modifies skill linked attribute.

**XML Element:** `skilllinkedattribute`


**XML Attributes:** precedence (String) - Optional precedence for stacking



**XML Elements:** name (String) - The skill name



**Notes:** The innertext of the node should be the bonus value. Limitations: None.





**Tags:** skill, linked, attribute





#### Example XML

```xml
<bonus><skilllinkedattribute precedence="1"><name>Pistols</name>2</skilllinkedattribute></bonus>
```


---


### specificskill



**Description:** Modifies a specific skill with a bonus value.

**XML Element:** `specificskill`


**XML Attributes:** precedence (String) - Optional precedence for stacking



**XML Elements:** name (String) - The name of the skill



**Notes:** bonus (String) - The bonus value. applytorating (Boolean) - Whether to apply to rating. condition (String) - Condition for the bonus. Limitations: None.





**Tags:** skill, specific, bonus





#### Example XML

```xml
<bonus><specificskill><name>Firearms</name><bonus>2</bonus><applytorating>true</applytorating><condition>Combat</condition></specificskill></bonus>
```


---


### swapskillattribute



**Description:** Swaps skill attribute.

**XML Element:** `swapskillattribute`


**XML Attributes:** None



**XML Elements:** attribute (String) - Available attributes for swapping



**Notes:** Multiple attribute elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** skill, attribute, swap





#### Example XML

```xml
<bonus><swapskillattribute><attribute>BOD</attribute><attribute>AGI</attribute></swapskillattribute></bonus>
```


---


### swapskillspecattribute



**Description:** Swaps skill specialization attribute.

**XML Element:** `swapskillspecattribute`


**XML Attributes:** None



**XML Elements:** attribute (String) - Available attributes for swapping



**Notes:** Multiple attribute elements can be used. The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** skill, specialization, attribute, swap





#### Example XML

```xml
<bonus><swapskillspecattribute><attribute>BOD</attribute><attribute>AGI</attribute></swapskillspecattribute></bonus>
```


---


### unlockskills



**Description:** Unlocks skills for the character.

**XML Element:** `unlockskills`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be empty or contain a description. Limitations: None.





**Tags:** unlock, skill, access, ability





#### Example XML

```xml
<bonus><unlockskills></unlockskills></bonus>
```


---




## Skill Level


### knowledgeskilllevel



**Description:** Modifies knowledge skill level.

**XML Element:** `knowledgeskilllevel`


**XML Attributes:** None



**XML Elements:** val (Decimal) - The knowledge skill level value



**Notes:** The innertext of the node should be empty. Limitations: None.





**Tags:** knowledge, skill, level





#### Example XML

```xml
<bonus><knowledgeskilllevel><val>3</val></knowledgeskilllevel></bonus>
```


---


### knowledgeskillpoints



**Description:** Modifies knowledge skill points.

**XML Element:** `knowledgeskillpoints`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the knowledge skill points value. Limitations: None.





**Tags:** knowledge, skill, points





#### Example XML

```xml
<bonus><knowledgeskillpoints>5</knowledgeskillpoints></bonus>
```


---


### skillgrouplevel



**Description:** Modifies skill group level.

**XML Element:** `skillgrouplevel`


**XML Attributes:** None



**XML Elements:** name (String) - The skill group name



**Notes:** val (Integer) - The skill group level value. The innertext of the node should be empty. Limitations: None.





**Tags:** skill, group, level





#### Example XML

```xml
<bonus><skillgrouplevel><name>Firearms</name><val>3</val></skillgrouplevel></bonus>
```


---


### skilllevel



**Description:** Modifies skill level.

**XML Element:** `skilllevel`


**XML Attributes:** None



**XML Elements:** name (String) - The skill name



**Notes:** val (Integer) - The skill level value. The innertext of the node should be empty. Limitations: None.





**Tags:** skill, level





#### Example XML

```xml
<bonus><skilllevel><name>Pistols</name><val>3</val></skilllevel></bonus>
```


---




## Social


### blackmarketdiscount



**Description:** Provides black market discount.

**XML Element:** `blackmarketdiscount`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the discount percentage. Limitations: None.





**Tags:** black-market, discount, social, purchase





#### Example XML

```xml
<bonus><blackmarketdiscount>10</blackmarketdiscount></bonus>
```


---


### burnoutsway



**Description:** Provides burnout's way discount.

**XML Element:** `burnoutsway`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the discount percentage. Limitations: None.





**Tags:** burnout, way, discount, social, purchase





#### Example XML

```xml
<bonus><burnoutsway>10</burnoutsway></bonus>
```


---


### composure



**Description:** Modifies Composure skill.

**XML Element:** `composure`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the Composure skill bonus value. Limitations: None.





**Tags:** composure, social, skill





#### Example XML

```xml
<bonus><composure>2</composure></bonus>
```


---


### contactkarma



**Description:** Modifies contact karma.

**XML Element:** `contactkarma`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the karma value. Limitations: None.





**Tags:** contact, karma, social, relationship





#### Example XML

```xml
<bonus><contactkarma>5</contactkarma></bonus>
```


---


### contactkarmaminimum



**Description:** Modifies contact karma minimum.

**XML Element:** `contactkarmaminimum`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the minimum karma value. Limitations: None.





**Tags:** contact, karma, minimum, social, relationship





#### Example XML

```xml
<bonus><contactkarmaminimum>5</contactkarmaminimum></bonus>
```


---


### erased



**Description:** Provides erased status.

**XML Element:** `erased`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or erased details. Limitations: None.





**Tags:** erased, social, reputation





#### Example XML

```xml
<bonus><erased /></bonus>
```


---


### fame



**Description:** Provides fame status.

**XML Element:** `fame`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be empty or fame details. Limitations: None.





**Tags:** fame, social, reputation





#### Example XML

```xml
<bonus><fame /></bonus>
```


---


### judgeintentions



**Description:** Modifies Judge Intentions skill.

**XML Element:** `judgeintentions`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the Judge Intentions skill bonus value. Limitations: None.





**Tags:** judge, intentions, social, skill





#### Example XML

```xml
<bonus><judgeintentions>2</judgeintentions></bonus>
```


---


### judgeintentionsdefense



**Description:** Modifies Judge Intentions skill for defense (being judged).

**XML Element:** `judgeintentionsdefense`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the Judge Intentions defense bonus value. Limitations: None.





**Tags:** judge, intentions, defense, social, skill





#### Example XML

```xml
<bonus><judgeintentionsdefense>2</judgeintentionsdefense></bonus>
```


---


### judgeintentionsoffense



**Description:** Modifies Judge Intentions skill for offense (doing the judging).

**XML Element:** `judgeintentionsoffense`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the Judge Intentions offense bonus value. Limitations: None.





**Tags:** judge, intentions, offense, social, skill





#### Example XML

```xml
<bonus><judgeintentionsoffense>2</judgeintentionsoffense></bonus>
```


---


### magicianswaydiscount



**Description:** Provides magician's way discount.

**XML Element:** `magicianswaydiscount`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the discount percentage. Limitations: None.





**Tags:** magician, way, discount, social, purchase





#### Example XML

```xml
<bonus><magicianswaydiscount>10</magicianswaydiscount></bonus>
```


---


### notoriety



**Description:** Modifies notoriety rating.

**XML Element:** `notoriety`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the notoriety value. Limitations: None.





**Tags:** notoriety, social, reputation, street





#### Example XML

```xml
<bonus><notoriety>2</notoriety></bonus>
```


---


### publicawareness



**Description:** Modifies public awareness rating.

**XML Element:** `publicawareness`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the awareness value. Limitations: None.





**Tags:** public, awareness, social, reputation





#### Example XML

```xml
<bonus><publicawareness>2</publicawareness></bonus>
```


---


### streetcred



**Description:** Modifies street cred rating.

**XML Element:** `streetcred`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the street cred value. Limitations: None.





**Tags:** street-cred, social, reputation, street





#### Example XML

```xml
<bonus><streetcred>2</streetcred></bonus>
```


---


### streetcredmultiplier



**Description:** Modifies street cred multiplier.

**XML Element:** `streetcredmultiplier`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The inner text of the node should be the multiplier value. Limitations: None.





**Tags:** street-cred, multiplier, social, reputation





#### Example XML

```xml
<bonus><streetcredmultiplier>1.5</streetcredmultiplier></bonus>
```


---




## Software


### activesoft



**Description:** Modifies active software.

**XML Element:** `activesoft`


**XML Attributes:** None



**XML Elements:** val (String) - The software value



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** active, software





#### Example XML

```xml
<bonus><activesoft><val>2</val></activesoft></bonus>
```


---


### skillsoft



**Description:** Modifies skill software.

**XML Element:** `skillsoft`


**XML Attributes:** None



**XML Elements:** val (String) - The software value



**Notes:** The innertext of the node should be empty. This opens a selection dialog. Limitations: None.





**Tags:** skill, software





#### Example XML

```xml
<bonus><skillsoft><val>2</val></skillsoft></bonus>
```


---




## Spirit


### freespiritpowerpoints



**Description:** Modifies free spirit power points.

**XML Element:** `freespiritpowerpoints`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the free spirit power points value. Limitations: None.





**Tags:** spirit, power, points, free





#### Example XML

```xml
<bonus><freespiritpowerpoints>5</freespiritpowerpoints></bonus>
```


---




## Text


### pushtext



**Description:** Pushes text to the character.

**XML Element:** `pushtext`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the text to push. Limitations: None.





**Tags:** text, push





#### Example XML

```xml
<bonus><pushtext>Custom text message</pushtext></bonus>
```


---


### pushtextforqualitygroup



**Description:** Pushes text for a quality group.

**XML Element:** `pushtextforqualitygroup`


**XML Attributes:** group (String) - The quality group name



**XML Elements:** None



**Notes:** The innertext of the node should be the text to push. Limitations: None.





**Tags:** text, push, quality, group





#### Example XML

```xml
<bonus><pushtextforqualitygroup group="SINner">Custom text message</pushtextforqualitygroup></bonus>
```


---




## Transhuman


### addecho



**Description:** Adds a new echo to the character.

**XML Element:** `addecho`


**XML Attributes:** forced (Boolean) - If present, bypasses requirements checking. select (String) - Forces a specific selection for the echo



**XML Elements:** None



**Notes:** The innertext of the node should be the name of the echo. Limitations: None.





**Tags:** echo, transhuman, add





#### Example XML

```xml
<bonus><addecho>Echo: Echo</addecho></bonus>
```


---


### prototypetranshuman



**Description:** Modifies prototype transhuman rating.

**XML Element:** `prototypetranshuman`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the prototype transhuman rating value. Limitations: None.





**Tags:** prototype, transhuman, rating





#### Example XML

```xml
<bonus><prototypetranshuman>2</prototypetranshuman></bonus>
```


---




## Unarmed


### unarmedap



**Description:** Modifies unarmed armor penetration.

**XML Element:** `unarmedap`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the armor penetration value. Limitations: None.





**Tags:** unarmed, armor, penetration





#### Example XML

```xml
<bonus><unarmedap>2</unarmedap></bonus>
```


---


### unarmedreach



**Description:** Modifies unarmed reach.

**XML Element:** `unarmedreach`


**XML Attributes:** None



**XML Elements:** None



**Notes:** The innertext of the node should be the reach value. Limitations: None.





**Tags:** unarmed, reach





#### Example XML

```xml
<bonus><unarmedreach>1</unarmedreach></bonus>
```


---






## Usage Guidelines

### Basic XML Structure

All bonus methods must be wrapped in a `<bonus>` element:

```xml
<bonus>
  <methodname attribute1="value1" attribute2="value2">
    <childElement>value</childElement>
  </methodname>
</bonus>
```

### Best Practices

- **Validation**: Always validate your XML against the schema before use
- **Combination**: Multiple bonus types can be combined in a single `<bonus>` element
- **Requirements**: Some bonus methods have specific requirements or limitations
- **Testing**: Test bonus methods in a development environment before production use

### Common Patterns

- **Attribute-based**: Most methods use XML attributes for configuration
- **Element-based**: Some methods use child elements for complex data
- **Value-based**: Many methods use the element's text content for values

## Adding Documentation

To add documentation to a bonus method, apply the `BonusMethodAttribute` with the structured approach:

```csharp
[BonusMethod(
    description: "What this bonus does",
    category: "Category name",
    xmlElementName: "xml_element_name",
    notes: "Additional notes or limitations",
    example: "Example XML usage",
    tags: new[] { "tag1", "tag2", "tag3" },
    xmlAttributes: "attribute1 (Type) - Description, attribute2 (Type) - Description",
    xmlElements: "element1 (Type) - Description, element2 (Type) - Description"
)]
public void methodname(XmlNode bonusNode)
{
    // Implementation
}
```

### Documentation Fields

| Field | Description | Example |
|-------|-------------|---------|
| `description` | What the bonus method does | "Modifies character attributes" |
| `category` | Grouping category for organization | "Attribute", "Skill", "Equipment" |
| `xmlElementName` | The XML element name | "attributebonus", "skillbonus" |
| `notes` | Limitations, special behavior, requirements | "Only works with active skills" |
| `example` | Complete XML example | `<bonus><attributebonus>2</attributebonus></bonus>` |
| `tags` | Searchable keywords | `["attribute", "bonus", "modifier"]` |
| `xmlAttributes` | XML attributes with types and descriptions | "value (int) - The bonus amount" |
| `xmlElements` | Child elements with types and descriptions | "skill (string) - The skill name" |

## Benefits

- **?? Automatic Discovery**: Methods are discovered using reflection
- **?? Rich Documentation**: Attributes provide comprehensive metadata
- **?? Code Integration**: Documentation stays with the code
- **?? Maintainable**: Changes to methods are automatically reflected
- **?? IDE Support**: IntelliSense shows attribute information
- **??? Categorization**: Methods are organized by type and purpose
- **?? Searchable**: Tags and categories make methods easy to find

---

*This documentation is generated automatically from the `AddImprovementCollection` class using T4 templates and reflection. Last updated: 2025-10-08 12:37:47*