In the old version of the thermostat card (prior to HA2023.12), it was easy to theme the colours to show differently if the room was in passive mode.  This became somewhat harder with the new version but below is a card_mod template to do just that.  

**Installing**
You need to create the file '/config/themes/custom_thermostat_theme/custom_thermostat_theme.yaml' and copy the below yaml into it.
Then in developer tools, call the service Frontend: Reload Themes.
You can now apply this theme to your thermostat card.

**Configuring**

There are a number of variables that can be set at the top, an only these need modifying to change the theming, as explained below:

**Colours**
* **--climate-auto-color** - the color of the slider and HVAC auto button in normal climate auto mode
* **--climate-heat-color** - the color of the slider and HVAC heat button in normal climate heat mode
* **--passive-auto-color** - the color of the slider and HVAC auto button in passive climate auto mode
* **--passive-heat-color** - the color of the slider and HVAC heat button in passive climate heat mode
* **--radial-glow-color** - the colour of the glow on the thermostat when the room is heating
* **--label-text-highlight-color** - the colour of the labels if demand is > 0% when not heating

**Buttons & Text**
* **--button-visibility** - when to hide or show the buttons.  To show, set this to visible
* **--extra-info-text** - extra text you can add after the temp range label.  This can be fixed text ie Passive Mode or a template value of an attribute as in the code below.
* **--extra-info-text-color** - the color of the extra text (--action-color will keep same as glow)


**Things to Note**

In some themes, the grey part of the slider maybe inconsistant with none themed (this theme) cards.  In order to correct this, place the following entries in the theme you are using and play with the values until you are satisfied.

```
custom-theme-control-circular-slider-high-color: var(--primary-background-color)
custom-theme-control-circular-slider-high-color-opacity: 0.75
custom-theme-slider-high-stroke-width: 24px
```

**Images of Themed Card**

![image](https://github.com/asantaga/wiserHomeAssistantPlatform/assets/11211952/f5894653-0e3a-4178-a0e6-1cf3fcccb951)
![image](https://github.com/asantaga/wiserHomeAssistantPlatform/assets/11211952/f12d49bb-c3e0-4e8f-88c2-12821cdc1406)

```
Custom Thermostat Theme:
    climate-auto-color: var(--green-color)
    climate-heat-color: var(--deep-orange-color)
    passive-auto-color: var(--light-green-color)
    passive-heat-color: var(--amber-color)
    radial-glow-color: var(--deep-orange-color)
    label-text-highlight-color: var(--deep-orange-color, inherit)
    extra-info-text-color: var(--action-color)
    button-visibility: hidden
    slider-color: var(--disabled-color)
    slider-opacity: var(--slider-theme-opacity)
    slider-passive-range-opacity: 1
    modes:
        light: {slider-theme-opacity: 0.3}
        dark: {slider-theme-opacity: 0.5}
    card-mod-theme: Custom Thermostat Theme
    card-mod-card-yaml: |
        ha-state-control-climate-temperature:
            .: |
                :host {
                    --extra-info-text: "{%- if state_attr(config.entity, 'is_passive') -%}Passive{%- elif is_state(config.entity, 'heat') -%}Manual{%- else -%}{{ states(config.entity) | title }}{%- endif -%}{%- if not is_state(config.entity, 'off') %} ⸱ {{ state_attr(config.entity, 'percentage_demand') }}%{%- endif -%}";
                    --slider-color:var(--disabled-color) !important;
                    --slider-opacity: var(--slider-theme-opacity) !important;
                    {% if state_attr(config.entity, 'is_passive') and is_state(config.entity, 'auto') %}
                        --slider-color: var(--passive-auto-color) !important;
                        --state-climate-auto-color: var(--slider-color) !important;
                        --slider-opacity: var(--slider-passive-range-opacity) !important;
                    {% elif state_attr(config.entity, 'is_passive') and is_state(config.entity, 'heat') %}
                        --slider-color: var(--passive-heat-color) !important;
                        --state-climate-heat-color: var(--slider-color) !important;
                        --slider-opacity: var(--slider-passive-range-opacity) !important;
                    {% endif %}
                }
            $:
                .: |
                    .buttons { visibility: var(--button-visibility); }
                    .info > p:last-of-type::after { content: "\a" var(--extra-info-text); white-space: pre; color: var(--extra-info-text-color) }
                    {% if (state_attr(config.entity,'percentage_demand') | float(0) > 0) %}
                        div.container {
                          .label { color: var(--label-text-highlight-color) !important; }
                        }
                    {% endif %}
                ha-control-circular-slider $: |
                    :host {
                        {# Set the slider colours #}
                        --control-circular-slider-high-color: var(--custom-theme-control-circular-slider-high-colord, var(--disabled-color)) !important;
                        --control-circular-slider-low-color: var(--slider-color) !important;
                        --control-circular-slider-background: var(--slider-color) !important;
                        --control-circular-slider-background-opacity: var(--slider-opacity) !important;
                        {# Set the radial glow colour and show it when there is demand even if it's not actively heating #}
                        {%- if (state_attr(config.entity, 'percentage_demand') | float(0) > 0) -%}
                            --action-color: var(--radial-glow-color) !important;
                        {%- endif -%}
                    }
                    .arc.arc-clear {
                        stroke-width: var(--custom-theme-slider-high-stroke-width, 25px);
                    }
                    path.arc.arc-colored.high {
                        stroke-width: 25px;
                        opacity: var(--custom-theme-control-circular-slider-high-color-opacity, var(--slider-theme-opacity)) !important;
                    }
                    .current {
                        stroke: color-mix(in srgb,var(--slider-color),#000 50%) !important;
                    }
                    .arc-current {
                        opacity: 0.5 !important;
                        stroke: var(--primary-text-color) !important;
                    }
                    .arc.arc-active.high {
                        opacity: 0 !important;
                    }
                    .target-border.high, .target-border.low {
                        stroke: var(--slider-color) !important;
                        opacity: 1 !important;
                    }

```