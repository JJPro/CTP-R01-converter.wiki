[![Sponsor](https://img.shields.io/badge/SupportMe-ko--fi-ff5e5b)](https://ko-fi.com/jjpro)
[![Sponsor](https://img.shields.io/badge/SupportMe-patreon-brightgreen)](https://patreon.com/jjpro)

## Demo 
  
- switch mode

  ![switch mode](assets/demo__switch_mode-1.gif)


## My Node-RED flows - inspirations to create your own awesome automations

- *throw* is a perfect trigger for toggling between modes. ([flow export](snippets/flow1.json))

  With one *throw*, it initiates the mode switch command, and makes the cube respond to it at the same time. 

  Brilliant! No need to touch z2m frontend for switching modes. 

  ![node-RED mode toggle](assets/nodered__mode_toggle_v4.png)
- homeoffice: ([flow export](snippets/flow2.json))
  - *rotate* - adjust monitor lightstrip brightness 
  - *flip90* - change lightstrip color 
  - *flip180* - toggle lightstrip on/off 
  - *shake*
    - turn on docking station
    - turn off docking station and all lights in the room
  - *tap*
    - *tap* with logo up - toggle my docking station on then off
    
      It's for solving a minor compatibility issue of M1 mac with the docking station. Sometimes my macbook can't wake my external monitor up from sleep, which can be solved by cutting the power, then power back on. 

      This automation is really convenient. 
    - *tap* on other sides - randomly pick a lighting effect to ambient lightstrip behind my monitor

  ![node-RED multistate actions](assets/nodered__multistate_actions.png)