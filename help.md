<div class="page_container" style="font-size: x-small;">

<div id="toc_container">

<span class="toc_span">adc_config</span> <span class="toc_span_items">[[#misc|Misc ↓]]</span> <span class="toc_span_items">[[#parameters|Params ↓]]</span> <span class="toc_span_items">[[#ports|Ports ↓]]</span>

</div>
This component configures the ADC unit either from parameters or JSON string input.

<div class="section_heading">

<span id="parameters" class="toc_span">Parameters</span>
<div class="toc_span_items">

[[#toc_container|Top ↑]]

</div>
<div class="toc_span_items">

[[#misc|Misc ↓]]

</div>
<div class="toc_span_items">

[[#ports|Ports ↓]]

</div>

</div>
{| class="wikitable table_params"
|-
! style="width: 60px"| name
! type
! description
! default
! min.
! max.
|-
| device_id
| integer
| The ADC Device number to be configured. For internal ADCs, this is the unit. For external ADCs, this is the address enumeration.
| 0
| 0
| 9
|-
| f_s_hz
| integer
| Total sampling frequency in Hz. With n channels enabled, the sampling frequency of each channel is f_s_hz/n Hz.
| 1000
| 100
| 1000000000
|-
| mode
| boolean
| The ADC conversion mode. False for Single-shot. True for Continuous.
| 0
| 0
| 1
|-
| channel_[0..15]
| integer
| Pin mapping for individual channels of this ADC instance/unit. For fixed-mapped ADC, any non-negative number means enabled channel.
| -1
| -1
| 999
|}

<div class="section_heading">

<span id="ports" class="toc_span">Ports</span> <span class="toc_span_items">[[#toc_container|Top ↑]]</span> <span class="toc_span_items">[[#misc|Misc ↓]]</span> <span class="toc_span_items">[[#parameters|Params ↑]]</span>

</div>
{| class="wikitable table"
|-
! In Ev.
! Description
|-
! class="ports"| init
! Initialise the ADC unit with the configuration defined in either the parameters or the [[#%5BIn%5DJSON|JSON]] input port.
|-
! Data In
! Description
|-
! class="ports"| <span id="[In]JSON">JSON</span>
! Alternative definition to the parameters to override. The format of it is:
{| class="wikitable"
|- style="background-color:#333333;"
| <span style="color:white;">{&quot;id&quot;:</span> <span style="color:red;">0</span> <span style="color:white;">,&quot;fs&quot;:</span> <span style="color:red;">1000</span> <span style="color:white;">,&quot;m&quot;:</span> <span style="color:red;">0</span> <span style="color:white;">,&quot;c0&quot;:</span> <span style="color:red;">-1</span> <span style="color:white;">,&quot;c1&quot;:</span> <span style="color:red;">123</span> <span style="color:white;">,&quot;c2&quot;:</span> <span style="color:red;">-1</span> <span style="color:white;">,&quot;c3&quot;:</span> <span style="color:red;">0</span> <span style="color:white;">, ... ,&quot;c15&quot;:</span> <span style="color:red;">-1</span> <span style="color:white;">}</span>

|}

|-
! Data Out
! Description
|-
! Out Ev.
! Description
|-
! class="ports"| <span id="[Out]done">--</span>
! Triggerred when the configuration is completed without any error
|-
! class="ports"| <span id="[Out]error">error</span>
! Triggerred when:
# <span>the same unit is already initialised</span>
# <span>the parameters are invalid</span>
# <span>the JSON port gives invalid format</span>

|}

<div class="section_heading">

<span id="misc" class="toc_span">Misc</span> <span class="toc_span_items">[[#toc_container|Top ↑]]</span> <span class="toc_span_items">[[#ports|Ports ↑]]</span> <span class="toc_span_items">[[#parameters|Params ↑]]</span>

</div>
{| class="wikitable"
|- class="fsm_row"
| style="width: 90px"| '''State Machine'''
| colspan="5"| None
|-
| class="heading-cell"| '''Toolbox'''
| Core
| class="heading-cell"| '''Version'''
| v1.0.
|
|
|-
| class="heading-cell"| '''Licence Type'''
| LGPLv3
| class="heading-cell"| '''Component Supplier'''
| [http://www.inx-systems.net inx ltd.]
|
|
|-
| class="heading-cell"| '''Minumum DCC'''
| A0000
| class="heading-cell"| '''Profiles'''
| All.
|
|
|}


</div>
