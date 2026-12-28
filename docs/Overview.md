**noble** operates as a proxy device, sitting between the virtual cycling app and the indoor trainer, bidirectionally translating the messages between BLE and DIRCON:

<p align="center">
  <img src="../assets/noble-diagram.png" alt="noble" width="500">
</p>

In the process of translating the message, **noble** is able to tweak the data as needed, before the message gets forwarded.  

For example, when **noble** is paired with an old bike trainer that does not report cadence (such as the Wahoo KICKR SNAP), and with a crank cadence sensor, **noble** can use the data from the cadence sensor notifications to **insert** the missing cadence value into the notifications sent by the trainer.  

Similarly, when **noble** is paired with a pedal power meter that is more accurate than the trainer's built-in power meter, **noble** can **replace** the power value in the notifications sent by the trainer, with the data received in the notifications from the pedal power meter. 

---

Last Edited: 2026-12-28 19:47:31 UTC <!-- last-edited -->
