[gtnh-velo](https://github.com/velolib/gtnh-velo) is a program to create graphs GT:NH graphs via YAML files. This page will cover how to create a project.

# Table of Contents
- [Table of Contents](#table-of-contents)
- [project.yaml](#projectyaml)
  - [Header](#header)
    - [Look](#look)
    - [Required Fields](#required-fields)
    - [Metadata](#metadata)
  - [Recipe](#recipe)
    - [Main Fields](#main-fields)
    - [Special Fields](#special-fields)

# project.yaml
Projects are the files that represent graphs using recipes. They are made using the data serialization language YAML. For a YAML syntax guide visit [this webpage](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).

> **Warning**  
> The project extension **must** be exactly `.yaml` and not `.yml`

## Header
The header is the first YAML document in the .yaml file. Technically this component is not required to run the graph generator, but it is required to create a title.

> **Note**  
> If you use Visual Studio Code, there is a header snippet [here](snippets/header.json)

### Look
```yaml
--- # example of a header
title: TGSless Benzene Power Plant
creator: velo
description: Benzene burning power line without TGS, and using LGTs with Shadowmetal Turbines
metadata:
  power output: Significant
  output state: Energy
  output handling: Full
  recycling: Full
--- # end of the header

# just for example
- m: industrial coke oven
  tier: EV
  I:
    oak wood: 4
  O:
    charcoal: 5
    wood tar: 375
  eut: 96
  dur: 6.4
# continue...
```
Notice how the header and the main document is separated by 3 
dashes. This is required to separate them while processing the file.  

### Required Fields
These are the required fields of the header:
- `title`  
The title of the graph, used in the graph output
- `creator`  
The creator(s) of the project, unused
- `description`  
The graph description, unused

> **Note**  
> The unused fields may be of use in the future

### Metadata
The metadata field is used to make it easier to read the specifics of the graph without having to generate the graph. This field is a standard for the built-in projects in the repository.

These are the accepted values for **Power Output**:
- **None**: Does not generate sufficient power to matter
- **Partial**: Generates energy to power part of itself
- **Sufficient**: Generates enough energy to power itself
- **Significant**: Generates energy as its main function

These are the accepted values for **Output State**:
- **Hot**: Hot material that needs to be cooled
- **Dust**: Dusts for various uses
- **Fluid**: Fluids, may be gas or liquid
- **Energy**: Energy via any means
- **Item**: General item
- **Misc**: Anything else

These are the accepted values for **Output Handling**:
- **None**: Only shows the relevant outputs
- **Partial**: Shows some but not all irrelevant outputs
- **Full**: Shows every single output
  
These are the accepted values for **Recycling**:
- **None**: Does not recycle outputs
- **Partial**: Recycles some outputs
- **Full**: Recycles all possible outputs


## Recipe
Recipes are the building blocks of a project. They input and output ingredients. Here is an example of a standard recipe:
```yaml
- m: industrial coke oven
  tier: EV
  I:
    oak wood: 4
  O:
    charcoal: 5
    wood tar: 375
  eut: 96
  dur: 6.4
```

### Main Fields
These are the fields that are used in standard recipes. More advanced fields will be covered in the next section. Every field here except for `target` and `number`. is required for all recipes.

> **Note**  
> If you use Visual Studio Code, there is a recipe snippet [here](snippets/recipe.json)

<table>
  <tr><th>Field</th><th>YAML</th><th>Description</th>
  <tr>
    <td>m</td>
    <td rowspan=7>

```yaml
- m: distillation tower
  group: oil
  tier: HV
  I:
    oil: 500
  O:
    sulfuric light fuel: 500
    sulfuric gas: 600
  eut: 480
  dur: 1.6
```
  </td>
    <td>The machine the recipe uses. Some abbreviations allowed</td>
  </tr>
  <tr>
    <td>group</td>
    <td>The group the recipe is in. This field is optional</td>
  </tr>
  <tr>
    <td>tier</td>
    <td>The power tier the machine will be overclocked in</td>
  </tr>
  <tr>
    <td>I</td>
    <td>The input materials of the recipe</td>
  </tr>
  <tr>
    <td>O</td>
    <td>The output materials of the recipe</td>
  </tr>
  <tr>
    <td>eut</td>
    <td>How much EU/t this this recipe takes</td>
  </tr>
  <tr>
    <td>dur</td>
    <td>The duration of the recipe</td>
  </tr>
  
  
  <tr>
    <td>target</td>
    <td>

```yaml
- m: chemical reactor
  tier: HV
  eut: 480
  dur: 4
  I:
    gelled toluene: 4
    nitration mixture: 200
  O:
    industrial tnt: 1
    diluted sulfuric acid: 150
  # balances the graph off of 0.125 itnt/s
  target:
    industrial tnt: 0.125
```
  </td>
    <td>

Balances the graph to a node based on the target output per second. Only 1 per project and mutually exclusive with `number`
  </tr>
  <tr>
    <td>number</td>
    <td>

```yaml
- m: distillation tower
  group: oil
  tier: HV
  I:
    oil: 500
  O:
    sulfuric light fuel: 500
    sulfuric gas: 600
  eut: 480
  dur: 1.6
  # balances the graph off of 1 distillation tower
  number: 1
```
  </td>
    <td>

Balances the graph to a node based on the locked machine's count. Only 1 per project and mutually exclusive with `target`
  </tr>
</table>

### Special Fields
<!-- TODO: Snippets for these too -->
These are the special fields used exclusively in their respective machines.
<table>
  <tr>
    <th>Field</th>
    <th>Machine</th>
    <th>YAML</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>heat</td>
    <td>Electric Blast Furnace, etc.</td>
    <td rowspan=2>

```yaml
- m: electric blast furnace
  tier: EV
  I:
    magnesium dust: 2
    titanium tetrachloride: 1000
  O:
    hot titanium ingot: 1
    magnesium chloride dust: 6
  eut: 480
  dur: 40
  coils: kanthal
  heat: 2140
  number: 1
```
  </td>
    <td>The minimum heat of the recipe</td>
  </tr>
  <tr>
    <td>coils</td>
    <td>Electric Blast Furnace, Chemical plant, etc.</td>
    <td>The selected coils for the EBF/Chem plant</td>
  </tr>
  <tr>
    <td>pipe_casings</td>
    <td>Chemical Plant</td>
    <td>

```yaml
- m: chemical plant
  tier: MV
  I:
    salt water: 1000
  O:
    sodium hydroxide: 3
    chlorine: 1000
    hydrogen: 1000
  eut: 120
  dur: 300
  coils: tungstensteel
  pipe_casings: tungstensteel
```

  </td>
    <td>The chemical plant pipe casings</td>
  </tr>
  <tr>
    <td>saw</td>
    <td>Tree Growth Simulator</td>
    <td>

```yaml
- m: tree growth simulator
  tier: LV
  I: {}
  O:
    ghostwood: 20
  eut: 32
  dur: 1
  saw_type: chainsaw
```
  </td>
    <td>
    
The selected saw for the EBF. Can be `saw`, `buzzsaw` or `chainsaw`

  </td>
  </tr>
  <tr>
    <td>mk</td>
    <td rowspan=2>Fusion Reactor</td>
    <td rowspan=2>

```yaml
- m: fusion
  tier: UHV
  I:
    helium-3: 375
    molten silver: 144
  O:
    tin plasma: 144
  eut: 49152
  dur: 0.8
  mk: 3
  start: 2
```

  </td>
    <td>The fusion reactor mk to overclock to</td>
  </tr>
  <tr>
    <td>start</td>
    <td>The recipe's minimum fusion reactor mk</td>
  </tr>
  <tr>
    <td>material</td>
    <td rowspan=2>Turbines</td>
    <td rowspan=2>

```yaml
- m: LGT
  tier: EV
  I:
    benzene: 1
  O: {}
  eut: 0
  dur: 0
  material: shadow
  size: large

```
  </td>
    <td>The turbine rotor material</td>
  </tr>
  <tr>
    <td>size</td>
    <td>The turbine rotor size</td>
  </tr>
</table>