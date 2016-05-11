- syntax : `[token],[operation_flag],[direction_flag],[angle_flag],[speed],[angle],[CR],[LF]`

- Use unsinged 8-bit integers
- Operation flag: `for drive : 'D' hex: 0x44`
- Direction-flag: `Either 'F' hex: 0x46  for forward, or 'B' hex: 0x42 for backward`
- Angle-flag    :  `Either 'R' hex : 0x52    for Right, or 'L' hex : 0x4c for Left`
- speed         :  `0 - 255`
- Angle         :  `0-90`
- CR            :  `0x0d`
- LF            :  `0x0a`

### video stream protocol

- syntax : `[token], [video_flag], [packet amount]`

- Use unsinged 8-bit integers

Recieve the first packet and get the amount of packets.
Store all following packets until all packets have been recieved and concatenate them into one byte array.
You now have the completed image and can display it.