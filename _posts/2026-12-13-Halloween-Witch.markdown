---
layout: post
title:  "Halloween Witch"
date:   2026-12-13
categories: Projects
thumbnail-img: /assets/halloween-witch-1.png

---

When shopping for Halloween decorations, I came across a jump-scare witch. When the button was pressed, the witch would leap into the air and begin cackling. It was terrifying and I screamed in the store. The sadistic part of my brain went straight to "How can I efficiently terrorise the neighbourhood on Halloween?"

The idea quickly evolved from simply connecting a PIR sensor in place of the trigger button to a jump-scaring animatronic that interacts with its victims afterwards. With the help of "modern software development practices", we were able to boil the lake and do it all!

The outcome was a witch that triggers when people come up to the front gate. She jumps up and shrieks, terrifying the unsuspecting trick-or-treaters, then starts a conversation by asking about their costume or posing another zany question. From there, the victims can chat with her.

![halloween-witch-1](/assets/halloween-witch-1.png){: width="30%" } 

On the night, the witch spooked several unsuspecting victims. Unfortunately, the way she spoke didn't encourage much conversation.

### How it works

At a high level, a PIR sensor detects motion, which triggers the witch's jump scare. Once the jump scare cycle has completed, an audio stream is set up with OpenAI's Realtime model, using a system prompt that establishes a witch character, provides conversation topics and allows expression tags. A text prompt is first injected to start the conversation, and then the model listens for audio. It returns text for each voice input, which is fed into ElevenLabs' expressive TTS engine to give it that iconic cackling witch voice. The trick-or-treaters can then respond and converse.

### Issues

Several issues needed to be overcome during development.

While the PIR sensor was good in concept, it was far too sensitive and caused many false positives. We also only wanted the witch to trigger when people approached, rather than on any presence. To do this, I added a confidence counter that increases while the PIR sensor is active and decays while it's inactive. The witch triggers when the counter crosses a threshold. The threshold and accumulation/decay values were tuned to get the right sensitivity.

Hardware-wise, the system was intended to run on a Raspberry Pi Zero 2 W. However, it's very difficult to get audio devices working on the Zero 2 W. Plan A was to use a Bluetooth UE Boom, but while it was perfect for audio output, its microphone wasn't sensitive enough. Plan B was a USB microphone, but I couldn't connect it to the Pi's micro-USB port. Given this all happened on the morning of Halloween, I ran the system off my laptop, with an Adafruit Feather as a serial controller.

### Future work for round two

Although the witch was functional on the night, several things could be improved.

The filtered PIR was OK but not great. It often triggered when no one was there, and reducing the sensitivity caused it to miss people. Adding a camera (and potentially a mmWave sensor), running something like a YOLO model, would significantly improve trigger accuracy. The image could also be given to the Realtime model as context, letting it comment on things such as costumes.

The witch's character was also extremely weak. While you could talk to her, she didn't encourage you to. More effort needs to go into a system prompt that creates a stronger character and keeps the conversation going.

[https://github.com/horatioPistachio/Halloween-Witch](https://github.com/horatioPistachio/Halloween-Witch)
