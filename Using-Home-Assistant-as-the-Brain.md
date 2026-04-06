# Good News/Bad News
If you've gotten this far, congratulations!  That's a great achievement.  That's the good news.  The bad news is that all that work only got you to the point that Home Assistant knows what button you pushed on the remote.  Now you have to create all the automations and scripts so that those buttons actually do something.  You're basically recreating in Home Assistant all the things the Harmony Hub used to do.  In the "more good news" category, you'll be able to control anything you can control in Home Assistant.  And with the new IR stuff in 2026.04.0 and later, that's a lot of things.  Maybe even more than you could've controlled with the Harmony Hub.
# General Overview
I have three things I'm controlling with Home Assistant and the Harmony Companion Remote.
1. A Sony TV (via a combination of the official HomeKit integration and the [HomeKit TV Remote integration](https://github.com/nikf86/homekit-tv-remote) available in HACS.
1. An OSMC box running Kodi (via the official Kodi integration).
1. An AppleTV (via the official AppleTV integration).

I have an automation that listens for the Key Press from the Harmoino OpenHub device and routes things as needed.  I have a helper that stores the device I'm controlling (so that the remote can switch which device is showing on the TV and which device HA is controlling).  And then I have a bunch of scripts for each button.  There's one "general" script for each button and then three more scripts for each button (one for each of the devices I have).
# Examples of All the Scripts
## The General Routing Script
This the the automation that listens for the KeyPress and then routes the action as appropriate.  The conditions in this automation are so that the remote doesn't really do anything if the TV is off (except turn the TV on using either the TV or Movie buttons on the remote).  That makes it somewhat kitty proof (don't ask).

If you look closely, you'll see that the volume controls go directly to a Bravia script.  That way the volume controls on the remote always control the TV remote no matter what device I'm controlling.  This replicates the function the Harmony Hub had to have a set of buttons that controlled the same thing no matter what device you selected.  Another thing you'll notice is that some of the states end with `_clicked` or `_long` and some don't.  Harmoino can define whether a button is a single click thing or something that you click or long press.  See [the Variables page](https://github.com/pkscout/Harmoino/wiki/Variables) for more information on that.
```
alias: Harmoino OpenHub
description: ""
triggers:
  - entity_id:
      - sensor.harmoino_openhub_key_press
    trigger: state
conditions:
  - condition: or
    conditions:
      - condition: state
        entity_id: media_player.sony_xr_65x90l_television
        state:
          - "on"
      - condition: template
        value_template: >-
          {{ trigger.to_state.state == 'tv_clicked' or trigger.to_state.state ==
          'movie_clicked' }}
        alias: If TV or Movie Button Clicked
actions:
  - choose:
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'off' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_power_off
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'tv_clicked' }}"
        sequence:
          - if:
              - condition: state
                entity_id: media_player.sony_xr_65x90l_television
                state: "off"
            then:
              - action: script.uc_general_power_on
                metadata: {}
                data: {}
          - metadata: {}
            data: {}
            action: script.uc_change_activity_to_kodi
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'tv_long' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_change_activity_to_tv
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'movie_clicked' }}"
        sequence:
          - if:
              - condition: state
                entity_id: media_player.sony_xr_65x90l_television
                state: "off"
            then:
              - action: script.uc_general_power_on
                metadata: {}
                data: {}
          - metadata: {}
            data: {}
            action: script.uc_change_activity_to_appletv
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'up' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_up
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'channel_up' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_channel_up
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'down' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_down
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'channel_down' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_channel_down
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'left' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_left_simple
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'right' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_right_simple
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'ok' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_select
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'exit' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_back
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'volume_up' }}"
        sequence:
          - action: script.uc_bravia_volume_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'mute' }}"
        sequence:
          - action: script.uc_bravia_volume_mute
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'volume_down' }}"
        sequence:
          - action: script.uc_bravia_volume_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'play' }}"
        sequence:
          - data: {}
            action: script.uc_general_playpause
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'pause' }}"
        sequence:
          - data: {}
            action: script.uc_general_playpause
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'stop' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_stop
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'red' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.reset_kodi_integration
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'menu' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_menu_simple
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'info' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_info
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'blue' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_system
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'forward' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_step_forward
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'forward_long' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_fast_forward
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'backward' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_step_back
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'backward_long' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_rewind
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'return' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_return
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number0' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num0
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number1' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num1
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number2' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num2
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number3' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num3
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number4' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num4
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number5' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num5
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number6' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num6
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number7' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num7
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number8' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num8
      - conditions:
          - condition: template
            value_template: "{{ trigger.to_state.state == 'number9' }}"
        sequence:
          - metadata: {}
            data: {}
            action: script.uc_general_num9
mode: queued
max: 10
```
## Switching to Another Device
This example switches to the AppleTV.  The `input_text.uc_activity` helper tells HA which device to have the remote control.  The general routing script calls this one when the TV activity button is clicked.
```
alias: UC Change Activity to AppleTV
sequence:
  - target:
      entity_id: input_text.uc_activity
    data:
      value: appletv
    action: input_text.set_value
  - action: script.uc_bravia_hdmi3
    data: {}
  - data: {}
    action: script.uc_appletv_wake
mode: queued
icon: mdi:remote
max: 10
```
## Doing Something When a Button Is Pressed
This is an example of a general button script that routes to a device specific script based on what device is in the helper.
### General Button Script
```
alias: UC General Down
sequence:
  - choose:
      - conditions:
          - condition: state
            entity_id: input_text.uc_activity
            state: kodi
        sequence:
          - data: {}
            action: script.uc_kodi_down
      - conditions:
          - condition: state
            entity_id: input_text.uc_activity
            state: appletv
        sequence:
          - data: {}
            action: script.uc_appletv_down
      - conditions:
          - condition: state
            entity_id: input_text.uc_activity
            state: bravia
        sequence:
          - data: {}
            action: script.uc_bravia_down
mode: queued
icon: mdi:remote
max: 10
```
### Device Specific Button Script
Here's the specific script for the Kodi down action that is called above.  Honestly, this just does one thing, so you could probably get away with just putting this in the general button script.  I have some device specific button scripts that are more complicated though, so to be consistent each device specific button gets it's own script.
```
alias: UC Kodi Down
sequence:
  - target:
      entity_id: media_player.verov
    data:
      method: Input.Down
    action: kodi.call_method
mode: queued
icon: mdi:remote
max: 10
```
## Turning Everything Off
When I press the OFF button, this turns everything off, which is really just the TV and suspending the AppleTV.  The Kodi device stays on all the time.  It also sets the helper to `none` so that at the next start there is no assumption about what device is active.
```
sequence:
  - data:
      value: none
    target:
      entity_id: input_text.uc_activity
    action: input_text.set_value
  - data: {}
    action: script.uc_bravia_poweroff
  - data: {}
    action: script.uc_appletv_suspend
alias: UC General Power Off
mode: queued
icon: mdi:remote
description: ""
max: 10
```