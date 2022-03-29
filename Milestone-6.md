# Linking of emulator and Android App
## Description
The linking is about connecting the emulator and application. If they are connected, they can communicate and send information.We plan on making this connection by using the MQTT broker.

## Functional requirements
1. The Android application must be able to connect to the MQTT broker.
2. The app shall be able to send information to the emulator via MQTT.
3. The emulator shall be able to receive information from applications via MQTT.

## Non Functional requirements
1. The information that is being sent from the application to the emulator should be correct.
2. Receiving and sending the information shall not take longer than 4 seconds.


