[![Sponsor](https://img.shields.io/badge/SupportMe-ko--fi-ff5e5b)](https://ko-fi.com/jjpro)
[![Sponsor](https://img.shields.io/badge/SupportMe-patreon-brightgreen)](https://patreon.com/jjpro)

## Supported Actions

- Operation Mode switch in Zigbee2MQTT
- Scene mode actions: 

  | Action           | additional attributes in payload |
  | ---------------- | -------------------------------- |
  | rotate_left      | action_angle                     |
  | rotate_right     | action_angle                     |
  | shake            | -                                |
  | throw            | -                                |
  | hold             | -                                |
  | side_up          | side                             |
  | flip_to_side     | side                             |
  | 1_min_inactivity | -                                |

- Action mode actions: 

  | Action           | additional attributes in payload |
  | ---------------- | -------------------------------- |
  | rotate_left      | action_angle                     |
  | rotate_right     | action_angle                     |
  | shake            | -                                |
  | throw            | -                                |
  | slide            | side                             |
  | tap              | side                             |
  | flip90           | side, action_from_side           |
  | flip180          | side, action_from_side           |
  | 1_min_inactivity | -                                |
