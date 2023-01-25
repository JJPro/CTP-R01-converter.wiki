# Aqara Magic Cube T1 Pro External Converter 
[![Sponsor](https://img.shields.io/badge/Sponsor-ko--fi-ff5e5b)](https://ko-fi.com/jjpro)
[![Sponsor](https://img.shields.io/badge/Sponsor-patreon-brightgreen)](https://patreon.com/jjpro)

A PR based on this converter is WIP, code will be migrated to the PR when this converter proves solid. 

PRs: 
- Koenkk/zigbee2mqtt.io#1833
- Koenkk/zigbee-herdsman-converters#5367

#### Issue Report & Feedback

 - Issue Report: [Issues](https://github.com/JJPro/CTP-R01-converter/issues)
 - Feedbacks: [Discussions](https://github.com/JJPro/CTP-R01-converter/discussions)

<details>
  <summary><h2>How to Use</h2></summary>

  1. Download `CTPR01.js` and put it in the same directory as Zigbee2MQTT `configuration.yaml` file. 
  2. Enable the external converter by adding the following to your Zigbee2MQTT `configuration.yaml`. 
      ```yml
      external_converters:
        - CTPR01.js
      ```
  3. Restart Zigbee2MQTT and pairing your device.
</details>

<details>
  <summary><h2>How to Upgrade</h2></summary>

  If you see `#requiresRemoval` in any of the commit messages since your last download/pull, you need to 
  - remove device from the network 
  - restart Zigbee2MQTT
  - restart HomeAssistant

  Otherwise, just restart Zigbee2MQTT.
</details>


## Demo 
  
- mode toggle

  ![toggle mode](assets/demo__switch_mode-1.gif)

## My Node-RED flows - inspirations to create your own awesome automations

- *throw* is a perfect trigger for automating mode toggle. 

  With one *throw*, it initiates the mode toggle command, and makes the cube respond to it at the same time. 

  Brilliant! No need to touch z2m frontend for toggling modes. 

  ![node-RED mode toggle](assets/nodered__mode_toggle_v4.png)
- [Check out all my flows](demos-and-flows)


## SUPPORT MY WORK

If the converter is helpful, and want to thank me for my work, consider buying me a coffee or another cube for more fun and testing. ❤️

**Thank You:**

<p>
  &nbsp;&nbsp;&nbsp;<a href="https://ko-fi.com/jjpro">
    <img src="assets/124lxlp-0.webp" width=200 />
  </a>
</p>
<p>
  &nbsp;&nbsp;&nbsp;<a href="https://patreon.com/jjpro">
    <img src="assets/124lx7c-0.jpg" width=200 />
  </a>
</p>