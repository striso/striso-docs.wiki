# Speakers/Amplifiers

The Striso board has an audio output and can be directly connected to an amplifier or headphones. Any guitar amplifier or home audio system should work well. However, many rechargeable (bluetooth) speakers have too much delay, even when using the aux jack. Besides the latency issue, power saving can be a problem as speakers might take too long to get back up, missing your first few notes after every break.

For a portable solution a bluetooth speaker with a power bank would be a great choice, so you won’t even need an external power bank to power the Striso board. I selected a couple of speakers and tested these. My personal favorite is the [Minirig 3](https://minirigs.co.uk/speakers/bluetooth-minirig-3). The Minirig is quite compact yet very loud, has an amazing bass for its size, a big accu and power bank function. It has a horrible power saving function, but luckily that can be turned off using a configuration app. The biggest downside is the quirky one-button interface, which makes its usage non-trivial.

The more expensive [Dali Katch](https://www.dali-speakers.com/products/katch/dali-katch/) that you can see in some of my videos also works very well and has more intuitive buttons and connections, though the on-off sounds and 10 minute auto power down can be annoying at times.

Below is an overview of tested speakers, feel free to add your own findings.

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
