# Speakers/Amplifiers

The Striso board has an audio output and can be directly connected to an amplifier or headphones. Any guitar amplifier or home audio system should work well.

For a portable solution a bluetooth speaker (with aux in) is a good option. However, many bluetooth speakers are optimized for listening music, and have too high latency (even via aux) or power saving features which make them unsuitable as instrument speaker. Hence this overview.
As the Striso board requires USB power, a speaker with powerbank feature is very useful, so no external powerbank is neccesary.
Here is an overview of tested speakers, feel free to add your findings.

### Bluetooth speakers

| Brand          | Name           | Price | Power bank | Aux latency | Sound notifications         | Auto power down          | Power save resume                            | Notes                                            |
| -------------- | -------------- | ----- | ---------- | ----------- | --------------------------- | ------------------------ | -------------------------------------------- | ------------------------------------------------ |
| Minirigs       | Minirig 3      | £140  | yes        | 0.9ms       | BT on/off (can be disabled) | 30 min (can be disabled) | 425ms delay + 2.5s fade in (can be disabled) | Aux power saving should be disabled with the app |
| Dali           | Katch          | €400  | yes        | 1.2ms       | on/off                      | 10 min                   | Barely audible tick                          |                                                  |
| Minirigs       | Minirig Mini 2 | £100  | no         | 0.9ms       | BT on/off (can be disabled) | 30 min (can be disabled) |                                              |                                                  |
| JBL            | Clip           |       | no         |             |                             |                          |                                              | Quick test, seemed to work OK                    |
|                |                |       |            |             |                             |                          |                                              |                                                  |
| UE             | Boom 2         |       |            |             |                             |                          |                                              | Unsuitable                                       |
| JBL            | Boombox        |       |            | 37ms        | on/off                      |                          | 360ms delay + 450ms fade in                  | Unsuitable                                       |
| Fresh 'n Rebel | Rockbox Brick  |       |            | 78ms        | on/off                      |                          |                                              | Unsuitable                                       |

#### Minirig 3 notes
The Minirig 3 is quite compact yet very loud, has an amazing bass for its size, a big accu and power bank function. It has a horrible aux power saving function, that must be turned off using the Android/iOS configuration app.
The biggest downside is the quirky one-button interface, which makes its usage non-trivial. To turn on the speaker and power bank function follow these steps (the order is important):

- Plug the Striso board USB cable into the OUT USB socket of the Minirig cable, and that cable in the Minirig power connector.
- Turn on the Minirig power bank function with a short button press.
- Connect the Striso board mini jack to one of the Minirig mini jacks to turn on the Minirig in Aux mode.

### Interesting/to test

Accu powered guitar amp with USB connection: https://www.karaoke-jo.nl/contents/nl/p5247.html
