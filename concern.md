# Potential Issues of Concern
[![Sponsor](https://img.shields.io/badge/SupportMe-ko--fi-ff5e5b)](https://ko-fi.com/jjpro)
[![Sponsor](https://img.shields.io/badge/SupportMe-patreon-brightgreen)](https://patreon.com/jjpro)

## 1. write to `0xffc0.0x0009` (aqaraOpple.mode)

```js
configure: async (device, coordinatorEndpoint, logger) => {
  ...
  // attr: 0x0009
  await endpoint.write('aqaraOpple', { mode: 1 }, manufacturerOptions.xiaomi);
  ...
}
```
This line is borrowed from other Xiaomi converters.

I can't find documentation on what `0x0009` (`mode` attribute) on `0xffc0` (`aqaraOpple` cluster) does, but most xiaomi remotes & switches have it in their converter definition. So I left it in for now, and it doesn't seem to cause any problems during my experiment. But Aqara's own hub never writes to this section during the pairing process. I'll probably remove this piece in official release. 


## 2. write to `0xffc0.0x00ff` (aqaraOpple.0x00ff)

```js
configure: async (device, coordinatorEndpoint, logger) => {
  ...
  await endpoint.write('aqaraOpple',
    {
      0x00ff: {
        value: [0x45, 0x65, 0x21, 0x20, 0x75, 0x38, 0x17, 0x69, 0x78, 0x53, 0x89, 0x51, 0x13, 0x16, 0x49, 0x58],
        type: 0x41
      }
    }
    , manufacturerOptions.xiaomi
  );
  ...
}
```

I observed this behavior from sniffing the pairing process with Aqara Hub M2. 

It wrote a different value for each pairing experiment. I randomly picked one to use. Not sure what it does though. 