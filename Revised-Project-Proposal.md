This is the revised proposal of an embedded system that modifies a cardboard pinball machine into an electrical game with "pinball-like" features. <br><br>

By: Rajeev, Liam, Vince and Jiabei <br><br>

## Project Overview:

The goal of this project is to create a pinball-like game by utilizing an electronic embedded system. The playing field will begin with the PinBox3000, which is a cardboard pinball setup. Various sensors and peripherals will be added to the PinBox to increase the complexity and replayability of the game. Additionally, there will be a user interface that displays the menu and score of the game for the user.

## Pinball Machine Features:

**Enhanced Ball Launcher**: The ball launcher will feature a precisely calibrated spring-loaded mechanism, allowing players to adjust the launch force using a user-friendly dial or slider interface. This feature will provide players with precise control over their shots, enabling them to fine-tune their strategies and aim for specific targets on the playfield.

**Interactive Ball Flippers**: Our mechanical flippers will be equipped with high-torque solenoids controlled by a system consisting of transistors, diodes, and resistors, where the Arduino boards will act as the central control units. These solenoids will be programmed to deliver rapid and responsive flipper action, mimicking the realistic movement of traditional pinball flippers. Additionally, the flipper buttons will be designed for comfortable and ergonomic operation, ensuring smooth and intuitive gameplay for players of all skill levels.

**Smart Hittable Pins**: Each pin on the playfield will be equipped with advanced vibration sensors capable of accurately detecting and measuring the force of impact from the pinball. These sensors will provide real-time feedback to the Arduino boards, allowing for dynamic scoring based on the strength and precision of each shot. Furthermore, the scoring algorithm will be customizable, allowing players to adjust the scoring criteria to suit their preferred difficulty level or gameplay style.

**User-Friendly Interface**: The game interface will feature a sleek and intuitive design, with clear and concise menu options displayed on the LCD screen. Players will navigate through the menu using tactile buttons conveniently located on the front panel of the pinball machine. Additionally, the interface will include helpful on-screen prompts and instructions to guide players through the setup process and gameplay mechanics.

**Realistic Sound Effects**: Our sound system will be equipped with high-fidelity speakers capable of delivering immersive audio effects throughout the gameplay experience. From the satisfying clack of the ball launcher to the dynamic soundtrack that reacts to in-game events, every sound will be carefully designed to enhance the excitement and immersion of playing pinball. Players will have the option to adjust the volume level to their preference, ensuring an enjoyable gaming experience in any environment.

**Dynamic Light System**: The LED light system will feature customizable lighting patterns and effects, with programmable RGB LEDs embedded throughout the playfield. These LEDs will be synchronized with gameplay events, such as flashing and changing colors when targets are hit or bonuses are activated. Additionally, the lighting effects will be fully adjustable, allowing players to customize the ambiance of their gaming experience to match their mood or preferences.

**A robot that obstructs ball movement**: A simple robot designed to obstruct ball movement that moves back and forth across the playfield, disrupting the ball's path. Consider implementing a wheel system beneath the board, similar to flipper mechanisms, to allow solenoids to propel the robot. It will then return to its original position based on its trajectory. Additionally, we can adjust the power of the solenoids based on the voltage input of the circuit, hence controlling the EM field intensity applied to the solenoids.

## Schedule:

**3/17**: Ball Launcher - Rajeev & Jiabei<br>
**3/28**: Ball Flippers - Vince & Liam<br>
**4/5**: Hittable Pins - Rajeev & Liam<br>
**4/14**: UI - Jiabei & Vince<br>
**4/28**: Sound - Jiabei<br>
**5/5**: Light System - Liam & Vince<br>
**5/12**: Robot - Rajeev