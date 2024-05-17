# Project Overview
Our project aims to enhance the cardboard game PinBox 3000 into a dynamic and interactive pinball game using embedded system design techniques. This project integrates various hardware components and sensors to create a fun and engaging game experience. 

## Team Members:
- Rajeev Rangaraju<br>
- Vince Crump<br>
- Jiabei Gong<br>
- Liam Fronk<br>

## Project Goals
- Create a functional pinball game with interactive features piece by piece
- Ensure the game is fun and engaging through playtesting and user feedback
- Document the design process, implementation, and testing

# Hardware Components
- [Arduino Uno REV 3](https://www.amazon.com/ARDUINO-A000073-ATMEGA328-Original-Version/dp/B007R9TUJE/ref=sr_1_3?crid=2COCWH1HK0VKA&dib=eyJ2IjoiMSJ9.FuS4JJoXz3cMw5_Vi8X2aDFAqLRDaMJSkroaZhdQMdiZSuWGwLcb74aQq9EggWoRjoHUpmzBsyAqx1mluTjKkAx7RYoJ1oFEMqFRnQvUF6D_-WxDgLxLkXNT7UYV7btT0tGF1CM5CyiR-G7fwsPQMMe40NH_hUzwLMgLzYRx_RqURPjUpfgWwxfugzej5p05uAPFscziIYMsrtSZPyrGK8XZ_XlQlNyFkewZbbMkdXc.4e10Tx936sGAc__GCwMmZ8PUdxE5N3mkNXuS_iZPDUY&dib_tag=se&keywords=arduino+uno+rev3&qid=1715971205&sprefix=arduino+rev+%2Caps%2C109&sr=8-3)
- Vibration Sensors
- Servo Motors
- [LCD Display](https://www.amazon.com/GeeekPi-Character-Backlight-Raspberry-Electrical/dp/B07S7PJYM6/ref=sr_1_6?crid=3GSK37JBGBYUF&dib=eyJ2IjoiMSJ9.25d0pPuL0Wi9nMKD3P8wiUKSjnU0wQPJhbixd65G-7uN5cGWLDgjAjUeLzFiGWxe9HOeXP7ygbairSW15BeAGXgvrGnVs8ypvzUle6dUAvPWP90EWNYwEvDQMJsoLFRzo-J-yaOzfexqe7rLxc4EKSI5oM_EuYys0F86KJfi9CbHCefiKmv3S2kg2ivnln1t59bSfBCf2sDj9ufnZO6GEPOGU7i1otki2h8INE18rtZOM8rz9-UbAFpjlppFmcISeUJob731yj6jHkYqPqMklD8FJhW2iXb3150q6yqvFhw.9Y6UWSpAg5iafGeMiwxvjCB_3_W4gRc9eEHEcJDXLtU&dib_tag=se&keywords=arduino+lcd&qid=1715971237&sprefix=arduino+lcd%2Caps%2C103&sr=8-6)
- [Breadboard](https://www.amazon.com/DEYUE-breadboard-Set-Prototype-Board/dp/B07LFD4LT6/ref=sr_1_4?crid=5Z8QVZBOOXLJ&dib=eyJ2IjoiMSJ9.pZcr8q-UKCNtfsQDJ7PSOsFKAs0dzrQJFwnmHQrTI3PNxbVLLS3gIXZnpyrUuJyJxiyM9zuhR4IxMqIZ958K6eR5fH1-r-5-Q2f62ZiWHZyHTc9YDZ4d-Tn8rihRTQkJUICtJF2jJ9Pkx6Cn7gC8SzXiewzs7OFJvAvsMUQkIZ7U9erxSt3WDTzN9FBiLxso9lLsizgAoKY8flKl1irSs3Co0KcY8YlgxreOdE4LPQk.t4jDQL5mr171SVwgl6kqsoDCX2aJImk7o7FUPG9AEb8&dib_tag=se&keywords=breadboard&qid=1715971319&sprefix=breadboard%2Caps%2C108&sr=8-4)
- LEDs (misc.)
- Buttons & Switches (misc.)
- Wires & Connectors (misc.)

# Software Components
- The complete code used for this project can be found on our [Github Repo](https://github.com/Jabaay/Pinball-Game/tree/main)

# Code Breakdown
- Each file plays a crucial role in the functionality of the game, from managing game logic to controlling hardware components and updating player scores.

## InitialServo
- **Initialization:** Initializes the servo motors and sets them to their initial positions at the start of the game.
- **Movement Control:** Controls the movement of the servo motors, allowing them to actuate the flippers to launch and interact with the pinball.
- **Timing:** Ensures the servo motors operate within specified timing parameters to provide consistent and accurate movement of the flippers.

## MotionSensorScore.ino
- **Reading Motion Sensor Inputs:** Reads inputs from motion sensors to detect player actions or movements within the game.
- **Scoring Logic:** Updates player's score based on the detected motion events accordingly, managed by the main game logic.

## VibrationLCD
- **Vibration Sensor Input:** Reads inputs from vibration sensors, which detect impacts or interactions with the pinball machine.
- **Score Tracking:** Increments the player's score based on the vibration sensor inputs.
- **Score Display on LCD:** Communicates with the LCD display to update the score in real-time.

## Final_Pinball_Sketch.ino
- **Reading Sensor Inputs:** Reads inputs from various sensors, including the vibration and motion sensors, to detect interactions with the pinball machine.
- **Controlling Servos:** Controls the movement of servo motors, which are responsible for operating the flippers on the pinball machine.
- **Updating Score:** Keeps track of the player's score based on their interactions with the game, such as hitting pins.
- **Displaying Score on LCD:** Communicates with the LCD display to update and show the current score.

# Reference
- [https://www.youtube.com/watch?v=iZI1GjCvIiw&list=PLMvaZYhf_9LJBIwP2qLtxxerO--k9GpaH&index=8](https://www.youtube.com/watch?v=iZI1GjCvIiw&list=PLMvaZYhf_9LJBIwP2qLtxxerO--k9GpaH&index=8)
- [https://forum.arduino.cc/t/my-own-pinball-machine/550756](https://forum.arduino.cc/t/my-own-pinball-machine/550756)





