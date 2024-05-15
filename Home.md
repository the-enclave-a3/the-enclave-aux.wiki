# The Enclave - Aux

- [The Enclave - Aux](#the-enclave---aux)
  - [Introduction](#introduction)
  - [Set up Build Environment](#set-up-build-environment)
  - [Contribute](#contribute)
  - [Equipment - Structure \& Macros](#equipment---structure--macros)
    - [File Structure](#file-structure)
    - [Macros](#macros)
      - [Helmets](#helmets)
      - [Vests/Armours](#vestsarmours)
      - [Uniforms](#uniforms)
      - [Units](#units)
      - [NVGs](#nvgs)
      - [Facewear](#facewear)
      - [Backpacks](#backpacks)
      - [Example](#example)
    - [ACE Extended Arsenal](#ace-extended-arsenal)
      - [Example](#example-1)
    - [Arsenal Whitelist](#arsenal-whitelist)
    - [Groundholder](#groundholder)
      - [Example](#example-2)


## Introduction

This wiki page will contain information pertaining to helping with development on The Enclave - Aux.

## Set up Build Environment

1. Clone this repository locally (<https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository>)
2. Run `tools\setup.bat` to install the latest version of hemtt
3. Run `hemtt dev` from within the repository root (if this step succeeds, you're all set up)

## Contribute

Pushing directly to the `main` branch is prohibited by default, all changes must be made on a branch first, and then merged into `main` through a pull request.
For more information see
* <https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging>
* <https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository>
* <https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests>

## Equipment - Structure & Macros

The most common scenario is adding/updating custom textures for equipment like helmets, armours and other gear. To make that process as straight-forward as possible, the following sections are going to detail the way in which texture files shall be named and structured, and explain the macros used to generate the necessary config code.

### File Structure

Files for new pieces of equipment are added in a new folder, sorted into the appropriate category folder as seen below. The new piece is referred to going forward as `var_classname`. Files must be named **exactly** like below.

* `addons\equipment_example`
  * `data`
    * `backpacks`
      * `var_classname`
        * `camo1_co.paa`
    * `facewear`
      * `var_classname`
        * `camo1_co.paa`
    * `helmets`
      * `var_classname`
        * `camo1_co.paa`
    * `nvgs`
      * `var_classname`
        * `camo1_co.paa`
    * `uniforms`
      * `var_classname`
        * `undersuit_co.paa`
    * `vests`
      * `var_classname`
        * `camo1_co.paa`
        * `camo2_co.paa`

Eg. for a new helmet called `mandoad_traditional`, the corresponding texture file would be `addons\equipment_example\data\mandoad_traditional\camo1_co.paa`.

### Macros

These macros are used to generate the necessary config code for new pieces of equipment. For each macro (if applicable) there can be found a list of possible subtypes to choose from as well a description for the various parameters.

New equipment definitions shall be added in the respective .hpp files inside the addon's `cfg` folder.

#### Helmets

**Macro:** `MACRO_HELMET(var_scope,var_classname,var_name,var_type)`
**Parameters:**
* `var_scope`: controls visibility of the item, 1 - hidden / 2 - visible
* `var_classname`: the internal name of the item, **must** be exactly the same as in the file path (see above).
  * Must be lowercase __only__
  * Must not start with a number
  * Must not contain any spaces or special characters except for underscores (_)
* `var_name`: the displayed name of the item, visible (eg) in the arsenal
  * Reference the table below in regards to naming schemes
* `var_type`: the sub-type of the item to use
  * Must be one of: `heavy`, `battle_master`, `viper`, `viper_vet`, `warlord`, `traditional`, `veteran`
**Naming Scheme:**
<table>
<tr><td>**Type**</td><td>**Format**</td></tr>
<tr><td>`heavy`</td><td>Heavy Mandalorian Helmet (Name)</td></tr>
<tr><td>`battle_master`</td><td>Mandalorian Battle Helmet (Name)</td></tr>
<tr><td>`viper`</td><td>Mandalorian Viper Helmet (Name)</td></tr>
<tr><td>`viper_vet`</td><td>Mandalorian Viper Veteran Helmet (Name)</td></tr>
<tr><td>`warlord`</td><td>Mandalorian Warlord Helmet (Name)</td></tr>
<tr><td>`traditional`</td><td>Mandalorian Traditional Helmet (Name)</td></tr>
<tr><td>`veteran`</td><td>Mandalorian Veteran Helmet (Name)</td></tr>
</table>

---

#### Vests/Armours

**Macro:** `MACRO_VEST(var_scope,var_classname,var_name,var_type)`
**Parameters:**
* `var_scope`: controls visibility of the item, 1 - hidden / 2 - visible
* `var_classname`: the internal name of the item, **must** be exactly the same as in the file path (see above).
  * Must be lowercase __only__
  * Must not start with a number
  * Must not contain any spaces or special characters except for underscores (_)
* `var_name`: the displayed name of the item, visible (eg) in the arsenal
  * Reference the table below in regards to naming schemes
* `var_type`: the sub-type of the item to use
  * Must be one of: `heavy_armour`, `battle_armour`, `super_light_armour`, `medium_armour`, `light_armour`
**Naming Scheme:**
<table>
<tr><td>**Type**</td><td>**Format**</td></tr>
<tr><td>`heavy_armour`</td><td>Heavy Mandalorian Armour (Name)</td></tr>
<tr><td>`battle_armour`</td><td>Mandalorian Battlemaster Armour (Name)</td></tr>
<tr><td>`super_light_armour`</td><td>Mandalorian Recon Armour (Name)</td></tr>
<tr><td>`medium_armour`</td><td>Medium Mandalorian Armour (Name)</td></tr>
<tr><td>`light_armour`</td><td>Traditional Mandalorian Armour (Name)</td></tr>
</table>

---

#### Uniforms

**__Important!__ Each uniform requires a corresponding unit to be created as well, using the same internal name (`var_classname`).**

**Macro:** `MACRO_UNIFORM(var_scope,var_classname,var_name)`
**Parameters:**
* `var_scope`: controls visibility of the item, 1 - hidden / 2 - visible
* `var_classname`: the internal name of the item, **must** be exactly the same as in the file path (see above).
  * Must be lowercase __only__
  * Must not start with a number
  * Must not contain any spaces or special characters except for underscores (_)
* `var_name`: the displayed name of the item, visible (eg) in the arsenal
  * Format: Mandalorian Undersuit (Name)
**Variant:** `MACRO_UNIFORM_SEAL(var_scope,var_classname,var_name)`
* Variant of the uniform with neck seal
  * **corresponding unit must also be created using `MACRO_UNIT_SEAL(...)`

---

#### Units

**Macro:** `MACRO_UNIT(var_scope,var_classname,var_name)`
**Parameters:**
* `var_scope`: controls visibility of the item, 1 - hidden / 2 - visible
* `var_classname`: the internal name of the item, **must** be exactly the same as in the file path (see above).
  * Must be lowercase __only__
  * Must not start with a number
  * Must not contain any spaces or special characters except for underscores (_)
* `var_name`: the displayed name of the item, visible (eg) in the arsenal
  * Format: Mandalorian (Name)
**Variant:** `MACRO_UNIT_SEAL(var_scope,var_classname,var_name)`
* Variant of the uniform with neck seal

---

#### NVGs

**Macro:** `MACRO_NVG(var_scope,var_classname,var_name,var_type)`
**Parameters:**
* `var_scope`: controls visibility of the item, 1 - hidden / 2 - visible
* `var_classname`: the internal name of the item, **must** be exactly the same as in the file path (see above).
  * Must be lowercase __only__
  * Must not start with a number
  * Must not contain any spaces or special characters except for underscores (_)
* `var_name`: the displayed name of the item, visible (eg) in the arsenal
  * Reference the table below in regards to naming schemes
* `var_type`: the sub-type of the item to use
  * Must be one of: `heavy_nv`, `rangefinder_r`, `recon_antenna_l`
**Naming Scheme:**
<table>
<tr><td>**Type**</td><td>**Format**</td></tr>
<tr><td>`heavy_nv`</td><td>Heavy NV Attachment (Name)</td></tr>
<tr><td>`rangefinder_r`</td><td>Rangefinder (Name)</td></tr>
<tr><td>`recon_antenna_l`</td><td>Recon Antenna (Name)</td></tr>
</table>

---

#### Facewear

**Macro:** `MACRO_FACEWEAR(var_scope,var_classname,var_name,var_type)`
**Parameters:**
* `var_scope`: controls visibility of the item, 1 - hidden / 2 - visible
* `var_classname`: the internal name of the item, **must** be exactly the same as in the file path (see above).
  * Must be lowercase __only__
  * Must not start with a number
  * Must not contain any spaces or special characters except for underscores (_)
* `var_name`: the displayed name of the item, visible (eg) in the arsenal
  * Reference the table below in regards to naming schemes
* `var_type`: the sub-type of the item to use
  * Must be one of: `heavy_belt`, `medium_belt`, `light_belt`, `pilot_belt`
**Naming Scheme:**
<table>
<tr><td>**Type**</td><td>**Format**</td></tr>
<tr><td>`heavy_belt`</td><td>Heavy Mandalorian Belt (Name)</td></tr>
<tr><td>`medium_belt`</td><td>Medium Mandalorian Belt (Name)</td></tr>
<tr><td>`light_belt`</td><td>Light Mandalorian Belt (Name)</td></tr>
<tr><td>`pilot_belt`</td><td>Mandalorian Pilot Belt (Name)</td></tr>
</table>

---

#### Backpacks

**Macro:** `MACRO_BACKPACK(var_scope,var_classname,var_name,var_type)`
**Parameters:**
* `var_scope`: controls visibility of the item, 1 - hidden / 2 - visible
* `var_classname`: the internal name of the item, **must** be exactly the same as in the file path (see above).
  * Must be lowercase __only__
  * Must not start with a number
  * Must not contain any spaces or special characters except for underscores (_)
* `var_name`: the displayed name of the item, visible (eg) in the arsenal
  * Reference the table below in regards to naming schemes
* `var_type`: the sub-type of the item to use
  * Must be one of: `jt12`
**Naming Scheme:**
<table>
<tr><td>**Type**</td><td>**Format**</td></tr>
<tr><td>`jt12`</td><td>JT-12 Jetpack (Name)</td></tr>
</table>

**Variant:** `MACRO_BACKPACK_LR(var_scope,var_classname,var_name,var_type)`
* Variant of the backpack with LR

---

#### Example

To add a new helmet `mandoad_traditional`, we would have to add the following to the addon's `cfg\Helmets.hpp`:
* `MACRO_HELMET(2,mandoad_traditional,Traditional Mandalorian Helmet (Mando'ad),traditional);`

### ACE Extended Arsenal

The equipment macros automatically create a binding for ACE Extended Arsenal. After creating a piece of equipment, this binding must be added in the addon's `XtdGearModels.hpp` file.

A new entry must be added in the class of the type of time created:
* Add a new line in the category's `camo` class `values[]` array and type in the `var_classname` of the equipment piece, in quotation marks
* Add a new line inside the `camo` class of the category with `class var_classname { label = "Name"; };`, where
  * `"Name"` is a minimal but descriptive name for the equipment, does not need to match `var_name` from previous steps

#### Example

To register the ACE Extended Arsenal binding for a new helmet `mandoad_traditional`, we'd add the following to the addon's `XtdGearModels.hpp` file:
```cpp
//...
        class GVAR(helmet) {
            //...
            class camo {
                //...
                values[] = {
                    "mandoad_traditional" // <--- added line
                };

                class mandoad_traditional { label = "Mando'ad Trad."; }; // <--- added line
            };
        };
//...
```

### Arsenal Whitelist

To make a new piece of equipment available in the whitelisted arsenals, it must be added to the arsenal type's whitelist. These whitelists are defined within the `arsenal` addon, inside of the folder `Whitelists`.

Find the appropriate whitelist file within and navigate to the equipment type's class (NVGs are added in the `Items` category). Depending on the type of equipment being added, add the following line:
* Helmets: `MACRO_WHITELIST(EGHELMET(equipment_example,var_classname));`
* Vests: `MACRO_WHITELIST(EGVEST(equipment_example,var_classname));`
* Uniforms: `MACRO_WHITELIST(EGUNIFORM(equipment_example,var_classname));`
* NVG: `MACRO_WHITELIST(EGNVG(equipment_example,var_classname));`
* Facewear: `MACRO_WHITELIST(EGFACEWEAR(equipment_example,var_classname));`
* Backpacks: `MACRO_WHITELIST(EGBACKPACK(equipment_example,var_classname));`
Where `equipment_example` is the addon that the piece of equipment was added to.

#### Example

To add a new helmet `mandoad_traditional` to the Common arsenal whitelist, we would need to add the following to `addons\arsenal\Whitelists\Common.hpp`:
```cpp
//...
class Headhear {
    MACRO_WHITELIST(EGHELMET(equipment_example,mandoad_traditional)); // <--- added line
};
//...
```

### Groundholder

Groundholders allow mission makers to place pieces of equipment on the ground. For the sake of convenience, all newly added equipment shall receive a groundholder definition in the addon's `cfg\Groundholders.hpp`. Backpacks are an exception, they do not need to be added as groundholders separately.

The following macros are in use:

* `MACRO_GH_HEADGEAR(GHELMET(var_classname),var_name)`
  * For helmets
  * `var_classname`: exactly the same as in the helmet's macro definition previously
  * `var_name`: exactly the same as in the helmet's macro definition previously
* `MACRO_GH_UNIFORM(GUNIFORM(var_classname),var_name)`
  * For uniforms
  * `var_classname`: exactly the same as in the uniform's macro definition previously
  * `var_name`: exactly the same as in the uniform's macro definition previously
* `MACRO_GH_VEST(GVEST(var_classname),var_name)`
  * For vests/armours
  * `var_classname`: exactly the same as in the vests's macro definition previously
  * `var_name`: exactly the same as in the vests's macro definition previously
* `MACRO_GH_ITEM(GNVG(var_classname),var_name)`
* `MACRO_GH_ITEM(GFACEWEAR(var_classname),var_name)`
  * For NVGs and facewear
  * `var_classname`: exactly the same as in the item's macro definition previously
  * `var_name`: exactly the same as in the item's macro definition previously

#### Example

To create a groundholder for a new helmet `mandoad_traditional` we would add the following to the addon's `cfg\Groundholders.hpp`:
* `MACRO_GH_HEADGEAR(mandoad_traditional,Traditional Mandalorian Helmet (Mando'ad));`
