[gtnh-velo](https://github.com/velolib/gtnh-velo) supports the configuration of graph generation. This includes technical and visual changes. This page will cover every configuration setting.

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Syntax](#syntax)
- [Standard Configuration Settings](#standard-configuration-settings)
  - [Config Version](#config-version)
  - [Graphviz Path](#graphviz-path)
  - [Power Line](#power-line)
  - [Fuel Blacklist](#fuel-blacklist)
  - [Output Format](#output-format)
  - [Rainbow Edges](#rainbow-edges)
  - [Duration Format](#duration-format)
  - [View on Completion](#view-on-completion)
  - [Print Bottlenecks](#print-bottlenecks)
  - [Use Bottleneck Exact Voltage](#use-bottleneck-exact-voltage)
  - [Bottleneck Minimum Voltage](#bottleneck-minimum-voltage)
  - [Maximum Bottlenecks](#maximum-bottlenecks)
  - [General Font](#general-font)
  - [Summary Font](#summary-font)
  - [Group Font](#group-font)
  - [Title Font](#title-font)
  - [Node Font Size](#node-font-size)
  - [Edge Font Size](#edge-font-size)
  - [Group Font Size](#group-font-size)
  - [Title Font Size](#title-font-size)
  - [Background Color](#background-color)
  - [Title Color](#title-color)
  - [Summary Color](#summary-color)
  - [Edge Color Cycle](#edge-color-cycle)
  - [Source and Sink Color](#source-and-sink-color)
  - [Nonlocked Node Color](#nonlocked-node-color)
  - [Locked Node Color](#locked-node-color)
  - [Positive Color](#positive-color)
  - [Negative Color](#negative-color)
  - [Power Units](#power-units)
  - [Graph Orientation](#graph-orientation)
  - [Line Style](#line-style)
  - [Rank Separator](#rank-separator)
  - [Node Separator](#node-separator)
  - [Combine Inputs](#combine-inputs)
  - [Combine Outputs](#combine-outputs)
- [Debug Settings](#debug-settings)

# Syntax
The configuration file uses YAML. For a YAML syntax guide visit [this webpage](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).  
Some special types used in the configuration file are:
- **HEX_COLOR**: String. Exclusively hex colors only
- **COLOR**: String. Like HEX_COLOR, but [Graphviz color definitions](https://graphviz.org/doc/info/colors.html) allowed too 
- **FONT**: String. System installed font

# Standard Configuration Settings
These are the configuration settings that are intended for standard usage. Most of the configuration options are type checked on startup.

## Config Version
**Key: CONFIG_VER**  
**Type: INTEGER**  
This is the version of the configuration file. **Do not change this as this is used to identify what version your config file is and whether or not to regenerate a new one.**

## Graphviz Path
**Key: GRAPHVIZ**  
**Type: STRING**    
Used to set the path of the graphviz/bin folder. Valid options:
- **'path'**: Gets the graphviz/bin folder via the PATH environment variable. Note that this does not work in fresh virtual environments.
- **Any valid path string**  : Needs to be surrounded by quotes. This is the path to the graphviz binaries folder.
```yaml
# Examples
GRAPHVIZ: 'C:\Program Files\Graphviz\bin'
GRAPHVIZ: path
```

## Power Line
**Key: POWER_LINE**  
**Type: BOOLEAN**  
This setting is used to toggle the burning of supported fuels that are not in the [DO_NOT_BURN](#fuel-blacklist) list. With this setting on the non-blacklisted leftover burnables are burned for power.

## Fuel Blacklist
**Key: DO_NOT_BURN**  
**Type: LIST of STRING**    
This setting is a list of burnable fuels that you do not want to burn manually with [Power Line](#power-line).
```yaml
DO_NOT_BURN: # If POWER_LINE is true, don't burn these
  - hydrogen
  - coal tar oil
  - phenol
  - naphtha
  - biomass
  - oil
  - steam
  - creosote oil
```

## Output Format
**Key: OUTPUT_FORMAT**  
**Type: STRING**  
This setting sets the output format. Here are the valid options:
- **png**  
This format has limited quality when zoomed in, but is best used for portability and sharing.
- **pdf**  
PDF allows for searching and copying the text in the output file.
- **svg**  
This format is like PDF, only difference is that it is compatible with more Unicode characters when using different fonts.

## Rainbow Edges
**Key: USE_RAINBOW_EDGES**  
**Type: BOOLEAN**  
This setting toggles the color cycle of [EDGECOLOR_CYCLE](#edge-color-cycle), which makes it easier to distinguish the colors of the graph lines by changing the colors.
<table>
  <tr>
    <th><img src='images/no_rainbow.png' alt='No Rainbow Edges'></th>
    <th><img src='images/yes_rainbow.png' alt = 'Yes Rainbow Edges'></th>
  </tr>
  <tr>
    <th><p align="center">Disabled</p></th>
    <th><p align="center">Enabled</p></th>
  </tr>
<table>

## Duration Format
**Key: DUR_FORMAT**  
**Type: STRING**    
Either `sec` to display seconds or `ticks` to display ticks. Changes the duration format in the output graph.

## View on Completion
**Key: VIEW_ON_COMPLETION**  
**Type: BOOLEAN**  
Toggles the automatic opening of the output file when the process is finished. 

## Print Bottlenecks
**Key: PRINT_BOTTLENECKS**  
**Type: BOOLEAN**  
Toggles the printing of bottlenecks. Turning this setting on while processing a big project might pollute the terminal.

## Use Bottleneck Exact Voltage
**Key: USE_BOTTLENECK_EXACT_VOLTAGE**  
**Type: BOOLEAN**  
This feature is not implemented yet.

## Bottleneck Minimum Voltage
**Key: BOTTLENECK_MIN_VOLTAGE**  
**Type: STRING**    
This feature is not implemented yet.

## Maximum Bottlenecks
**Key: MAX_BOTTLENECKS**  
**Type: INTEGER**  
The maximum amount of bottlenecks to print in the terminal.

## General Font
**Key: GENERAL_FONT**  
**Type: FONT**  
The font used for nodes and edges. Selected font has to be installed in your system.
> For all font options: Unicode characters only work on unicode supporting fonts in formats other than svg, outputting as svg will allow unicode characters using most fonts.

## Summary Font
**Key: SUMMARY_FONT**  
**Type: FONT**  
The font used for the summary panel. Selected font has to be installed in your system. Highly recommended to use a unicode-supporting font or outputting as an svg.

## Group Font
**Key: GROUP_FONT**  
**Type: FONT**  
The font used for group titles. Selected font has to be installed in your system.

## Title Font
**Key: TITLE_FONT**  
**Type: FONT**  
The font used for the graph title. Selected font has to be installed in your system. To set your graph title, visit [Projects](Projects#header)

## Node Font Size
**Key: NODE_FONTSIZE**  
**Type: INTEGER**  
The size of the font used in nodes.

## Edge Font Size
**Key: EDGE_FONTSIZE**  
**Type: INTEGER**  
The size of the font used in edges.

## Group Font Size
**Key: GROUP_FONTSIZE**  
**Type: INTEGER**  
The size of the font used in group titles.

## Title Font Size
**Key: TITLE_FONTSIZE**  
**Type: INTEGER**  
The size of the font used in the graph title.

## Background Color
**Key: BACKGROUND_COLOR**  
**Type: COLOR**  
The color of the background.

## Title Color
**Key: TITLE_COLOR**  
**Type: COLOR**  
The color of the graph title. The recommended color is a color that is contrasting to the background.

## Summary Color
**Key: SUMMARY_COLOR**  
**Type: COLOR**  
The color of the summary's border. The recommended color is a color that is contrasting to the background.

## Edge Color Cycle
**Key: EDGECOLOR_CYCLE**  
**Type: LIST of HEX_COLOR**  
This is the list of colors that will be cycled through if using [USE_RAINBOW_EDGES](#rainbow-edges). Note that only hex colors are supported, surrounded by quotes.
```yaml
EDGECOLOR_CYCLE:
  - '#ff6961'
  - '#ffb480'
  - '#f8f38d'
  - '#42d6a4'
  - '#08cad1'
  - '#59adf6'
  - '#9d94ff'
  - '#c780e8'
```

## Source and Sink Color
**Key: SOURCESING_COLOR**  
**Type: COLOR**  
The color of the source and sink nodes.

## Nonlocked Node Color
**Key: NONLOCKED_COLOR**  
**Type: COLOR**  
The color of nonlocked nodes.

## Locked Node Color
**Key: LOCKEDNODE_COLOR**  
**Type: COLOR**  
The color of locked nodes. Locked nodes are nodes that are set using `target:` or `number:`

## Positive Color
**Key: POSITIVE_COLOR**  
**Type: COLOR**  
The color of used in the summary to denote a surplus

## Negative Color
**Key: NEGATIVE_COLOR**  
**Type: COLOR**  
The color of used in the summary to denote a deficit

## Power Units
**Key: POWER_UNITS**  
**Type: STRING**  
The unit of power used in nodes and the summary. Valid options are:
- **auto**: Automatically sets this setting to the highest voltage machine in the project
- **eut**: Use absolute EU/t numbers
- **Any power tier**: Converts EU/t into selected power tier amps. Needs to be lowercase, Example: `ev`, `luv`, `lv`

## Graph Orientation
<!-- TODO: Provide examples  -->
**Key: ORIENTATION**  
**Type: STRING**  
The orientation of the graph. Valid options are:
- **'TB'**
- **'LR'**
- **'BT'**
- **'RL'**

## Line Style
<!-- TODO: Provide examples  -->
**Key: LINE_STYLE**  
**Type: STRING**   
What type of line to use. Valid options are:
- **'line'**
- **'spline'**
- **'polyline'**
- **'curved'**
> **Note**  
> Spline is recommended

## Rank Separator
**Key: RANKSEP**  
**Type: STRING**    
Sets the desired rank separation, in inches. Note that this option accepts floats as a string!
> **Warning**  
> This option may be ignored if it is too small.

## Node Separator
**Key: NODESEP**  
**Type: STRING**    
Sets the desired minimum space between nodes. Note that this option accepts floats as a string!
> **Warning**  
> This option may be ignored if it is too small.

## Combine Inputs
<img src='images/meta_node_i.png' align='right'>

**Key: COMBINE_INPUTS**  
**Type: BOOLEAN**  
Toggles whether or not to visually create a meta-node to combine inputs instead of taking from the source directly.


## Combine Outputs
<img src='images/meta_node_o.png' align='right'>

**Key: COMBINE_OUTPUTS**  
**Type: BOOLEAN**  
Toggles whether or not to visually create a meta-node to combine outputs instead of outputting to the sink directly.

# Debug Settings
**Type: BOOLEAN**  
You should probably only change these when developing, but here they are:
- `DEBUG_LOGGING`: true  
Toggles debug logging
- `DEBUG_SHOW_EVERY_STEP`: false  
Outputs a graph at every significant step
- `SHOW_MACHINE_INDICES`: false  
Toggles the visibility of machine indices in the final graph
- `STRIP_BRACKETS`: true  
Toggles the stripping of square bracket tags in I/O, such as `[recycle] chlorine`, etc.