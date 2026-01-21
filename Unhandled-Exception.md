### This unhandled exception only started occurring after I switched to running the GNU Radio script without a GUI and in the command line. Not sure if there was just no offending traffic before this or if that caused some change in behavior.


***
`Datetime: 2026-01-21 09:40:55`
`POSITION_APP 43b57904 -> ffffffff 36.7607808,-119.8047232`

`Datetime: 2026-01-21 09:40:58`
`POSITION_APP 43b57904 -> ffffffff 36.7607808,-119.8047232`

`Datetime: 2026-01-21 09:41:35`
`Unknown Nodeinfo_app parse error`
`NODEINFO_APP id: "!a9e33d3e"`
`long_name: "Micro node 2"`
`short_name: "PFR"`
`macaddr: "\325\225\251\343=>"`
`hw_model: RAK4631`
`public_key: "\311\315\260\305R\201m\016\311\016\236\306\316\340\352=**\017\331\217\201\346\303\'\270\327\266\376u\311:"`
`is_unmessagable: true`


`Datetime: 2026-01-21 09:43:53`
`POSITION_APP 43b57904 -> ffffffff 36.7607808,-119.8047232`

`Datetime: 2026-01-21 09:45:25`
`POSITION_APP d6e6722c -> ffffffff 37.250662399999996,-121.81831679999999`

`Datetime: 2026-01-21 09:46:04`
`Function failed. Reason: Error parsing message with type 'meshtastic.protobuf.Telemetry'`
`Traceback (most recent call last):`
  `File "/home/seth/Downloads/meshtastic_sdr/python scripts/meshtastic_gnuradio_RX.py", line 307, in <module>`
    `networkParse(args.net, args.port, meshtasticFullKeyHex)`
  `File "/home/seth/Downloads/meshtastic_sdr/python scripts/meshtastic_gnuradio_RX.py", line 285, in networkParse`
    `protobufMessage = decodeProtobuf(decryptedData, msb2lsb(extractedData['sender'].hex()), msb2lsb(extractedData['dest'].hex()) )`
                      `^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^`
  `File "/home/seth/Downloads/meshtastic_sdr/python scripts/meshtastic_gnuradio_RX.py", line 226, in decodeProtobuf`
    `env.ParseFromString(data.payload)`
`google.protobuf.message.DecodeError: Error parsing message with type 'meshtastic.protobuf.Telemetry'`

`During handling of the above exception, another exception occurred:`

`Traceback (most recent call last):`
  `File "/home/seth/Downloads/meshtastic_sdr/python scripts/meshtastic_gnuradio_RX.py", line 313, in <module>`
    `meshPacketHex = dataExtractor(args.input)`
                    `^^^^^^^^^^^^^^^^^^^^^^^^^`
  `File "/home/seth/Downloads/meshtastic_sdr/python scripts/meshtastic_gnuradio_RX.py", line 112, in dataExtractor`
    `'dest' : hexStringToBinary(data[0:8]),`
                               `~~~~^^^^^`
`TypeError: 'NoneType' object is not subscriptable`
