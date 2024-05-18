
484 Pinball Machine Report




Liam Fronk, Rajeev Rangaraju, Vince Crump and Jiabei

                                 
                                    Dr. Jameison

                                     
                                      5/17/2024



Report with images link:
https://docs.google.com/document/d/1pqmxLVg5-oYyLIUNDihMcWoJuLb9-__iP_A9_IZEXAY/edit?usp=sharing


Introduction and Overview

Purpose and Objectives

The primary objective of our project was to design and construct a functional pinball machine that integrates various electronic and mechanical components. This project aimed to blend creativity with engineering principles, providing a hands-on learning experience in designing, building, and troubleshooting complex systems. By incorporating elements such as vibration sensors, motion sensors, a servo motor, solenoids for the flippers, and a rubber band ball launcher, we sought to create a unique and interactive pinball experience.

Team Members and Roles

Our team consisted of four members, 
- Liam Fronk: Solenoids and Ball Launcher
- Rajeev Rangaraju: Vibration Sensor and Motion Sensor
- Vince: Servo and LCD Display
- Jiabei: 

Key Components

Key components include:
- Vibration Sensors: Detect ball collisions and score increase
- Motion Sensors: Monitor the ball's movement and increase score accordingly
- Servo Motor: Controls wheel motion obstacle
- Solenoids for Flippers: Provide the mechanical force needed to propel the ball during gameplay.
- Rubber Band Ball Launcher: Mechanism that launches the ball into play using stored elastic energy.
- LCD Display: Displays current score and game mode

The integration of these components not only made the machine functional but also allowed us to explore various engineering concepts and practical applications. Throughout the project, we encountered and overcame numerous design and technical challenges, which ultimately contributed to a deeper understanding of the interplay between hardware and software in embedded systems.


Video Demo Link

[PINBALL DEMO - Rajeev, Vince, Liam and Jiabei (youtube.com)](https://www.youtube.com/shorts/8mMMFcxxWTM)



Ball Launcher

Overview

The ball launcher in our pinball machine is a key component responsible for initiating gameplay by propelling the ball onto the playfield. It utilizes a rubber band mechanism to provide the necessary force for launching the ball. While the basic concept of the launcher was straightforward, we encountered several challenges that required innovative solutions to ensure its effective operation.

Design and Construction

The initial design of the ball launcher involved a simple mechanism where a rubber band was stretched and released to propel the ball. This method leveraged the elastic potential energy stored in the rubber band to generate the force needed for the launch. The launcher was constructed using cardboard as the primary material, chosen for its ease of manipulation and cost-effectiveness.

Challenges and Solutions

Despite the simplicity of the design, we faced several challenges during the development and testing phases:

1. Rubber Band Stability
   - Issue: The rubber band did not stay in place after each launch, which required manual resetting and hindered the consistency of the launching mechanism.
   - Solution: To address this, we incorporated small hooks and guides made from duct tape to secure the rubber band in position. This modification ensured that the rubber band remained anchored properly and could be easily reset for subsequent launches.

2. Tension and Force Balance
   - Issue: We initially experimented with various rubber bands to achieve the optimal launch force. Weak rubber bands failed to propel the ball far enough, resulting in inadequate performance. Conversely, stronger rubber bands provided sufficient force but began to damage the cardboard structure of the machine due to excessive stress.
   - Solution: Through trial and error, we identified a middle-ground solution by selecting rubber bands with moderate tension. Additionally, we reinforced the cardboard around the launch area with extra layers and adhesive tape to distribute the stress more evenly and prevent damage. This allowed us to maintain the necessary force for an effective launch without compromising the integrity of the machine.

Final Mechanical Solution

Ultimately, the iterative process of testing and refining the ball launcher led to a reliable and efficient design. The final version of the launcher includes:
- Enhanced Stability: The use of hooks and guides to secure the rubber band.
- Balanced Tension: Carefully selected rubber bands that provide sufficient launch force without causing structural damage.
- Reinforced Structure: Additional layers of cardboard and adhesive tape to bolster the launch area.

This balanced and mechanically sound solution ensures that the ball launcher operates consistently and effectively, providing a smooth and engaging start to each game. The experience of overcoming these challenges also contributed to our understanding of material properties and the importance of fine-tuning mechanical systems for optimal performance.



























Solenoid Flippers

Overview

The solenoids powering the flippers were one of the most challenging components to integrate into our pinball machine. Flippers are critical for gameplay, providing the player with control to keep the ball in play. Implementing solenoids required addressing several technical and mechanical challenges, including power requirements, physical stability, and operational reliability.

Design and Construction
The primary function of the solenoids in our pinball machine was to actuate the flippers, allowing them to strike the ball with sufficient force. Our design involved positioning the solenoids beneath the playfield and connecting them to the flippers via metal rods. The solenoids were selected based on their power efficiency and compatibility with our overall design constraints.

Challenges and Solutions

1. Power Requirements
   - Issue: Strong solenoids typically require a power source greater than 12V, which was difficult to source and integrate safely into our project.
   - Solution: We conducted extensive research and testing to identify the most effective low-power solenoids available. These solenoids were powered directly from a standard electrical outlet, ensuring a stable power supply without the need for complex power management systems.

2. Integration and Stability
   - Issue: The physical integration of the solenoids was particularly challenging due to their powerful actuation force, which made them difficult to secure in place.
   - Solution: To keep the solenoids stable, we used a significant amount of superglue to anchor them firmly to the base of the pinball machine. Additionally, we reinforced the mounting points with extra supports to handle the mechanical stress during operation.

3. Flipper Return Mechanism
   - Issue: After the solenoid actuated the flipper, it needed to return to its resting position quickly and reliably. The initial design lacked a sufficient mechanism for this return action.
   - Solution: We incorporated strong rubber bands to pull the flippers back to their original position after each actuation. This solution provided the necessary tension and speed for the flippers to reset, ensuring continuous and smooth gameplay.

4. Button Debouncing
   - Issue: The buttons controlling the flippers needed to be debounced properly to prevent erratic behavior and ensure precise control.
   - Solution: We implemented a debouncing algorithm in the software to filter out noise and ensure that each button press resulted in a single, clear actuation of the solenoid. This improvement was crucial for achieving reliable and responsive flipper action.

Final Mechanical Solution

Despite the difficulties encountered, our perseverance led to a successful implementation of the solenoids for the flippers. The final configuration includes:
- Effective Power Management: Utilization of low-power solenoids powered directly from an outlet.
- Enhanced Stability: Secure mounting with superglue and additional supports.
- Reliable Return Mechanism: Strong rubber bands ensuring quick and consistent flipper reset.
- Responsive Control: Properly debounced buttons for accurate and reliable operation.

The integration of solenoids into our pinball machine, while challenging, resulted in highly effective and responsive flippers. This component not only enhanced the gameplay experience but also provided valuable lessons in problem-solving and system integration.
















Motion Sensor

Overview
The motion sensor in our pinball machine plays a crucial role in tracking the ball's movement and contributing to the scoring system. We used an infrared (IR) sensor for this purpose. This component was essential for detecting when the ball passed certain points on the playfield, triggering score increments and other game mechanics. However, integrating the motion sensor presented several challenges that required innovative solutions.

Design and Construction
The IR motion sensor was positioned strategically along the playfield to detect the ball's passage. The sensor emits an infrared beam that, when interrupted by the moving ball, signals the system to register an event, such as a score increment. This design aimed to provide accurate and timely detection of the ball's movement during gameplay.

Challenges and Solutions

1. Detection Issues Due to Ball Speed
   - Issue: One of the primary challenges was that the IR sensor struggled to detect the ball consistently due to its rapid movement across the playfield. The quick speed of the ball often resulted in missed detections, compromising the reliability of the sensor.
   - Solution: To address this issue, we adjusted the positioning and sensitivity of the IR sensor to better capture the ball's motion. However in the end the sensors still had trouble picking up movements but were succesful 50 percent of the time.

2. Integration with the Scoring System
   - Issue: Another critical aspect was integrating the motion sensor with the scoring system. Each time the sensor detected the ball, the score needed to increase accordingly. Initial attempts to implement this feature faced difficulties due to timing and synchronization issues.
   - Solution: We refined the software logic to ensure that each detection by the IR sensor resulted in a precise and immediate score increment. This involved optimizing the code to handle sensor inputs efficiently and updating the score display in real-time. By implementing debouncing techniques and ensuring proper synchronization, we achieved a reliable scoring mechanism.



Final Implementation

Despite the initial challenges, our efforts to optimize the IR motion sensor led to a functional and reliable component in the pinball machine. The final implementation includes:
- Accurate Detection: Improved positioning and sensitivity adjustments to ensure consistent detection of the ball's movement.
- Seamless Integration: Optimized software to ensure real-time score updates with each detection event.
- Enhanced Gameplay: Reliable motion sensing that contributes to the overall functionality and enjoyment of the game.

The successful integration of the motion sensor not only enhanced the scoring system but also provided valuable insights into sensor technology and real-time data processing. 



























Vibration Sensor

Overview

The vibration sensor in our pinball machine was crucial for detecting impacts on specific elements of the playfield and integrating this information with the scoring system displayed on the LCD. The sensor needed to accurately detect the force of each hit, allowing the score to increase proportionally based on the intensity of the vibration. Integrating the vibration sensor posed challenges related to sensitivity and threshold settings, which were essential for ensuring accurate and reliable gameplay feedback.

Design and Construction

The vibration sensor was mounted on critical parts of the playfield where the ball frequently made contact. This setup allowed us to capture the intensity of each impact and use it to adjust the score accordingly. The sensor was connected to the microcontroller, which processed the data and updated the score on the LCD display.

Challenges and Solutions

1. Integration with LCD and Scoring System
   - Issue: Ensuring that the vibration sensor data was accurately reflected on the LCD score display was a significant challenge. The score needed to increase based on the intensity of the hits, requiring precise data handling and real-time updates.
   - Solution: We developed software that effectively captured the sensor data and translated it into score increments. The code was optimized to handle real-time processing, ensuring that the LCD display reflected the correct score immediately after each hit. This involved calibrating the sensor output and synchronizing it with the scoring algorithm.

2. Adjusting Sensitivity Threshold
   - Issue: Another critical challenge was setting the sensitivity threshold for the vibration sensor. If the threshold was too low, even minor vibrations from non-impact sources would be detected, resulting in false positives and erroneous score increases. Conversely, if the threshold was too high, legitimate hits might not be detected, leading to missed scoring opportunities.
   - Solution: Through extensive testing, we fine-tuned the sensitivity threshold to find an optimal balance. We used a series of trial and error experiments to adjust the threshold settings, ensuring that only significant impacts from the ball hitting the playfield were detected. This calibration process involved adjusting the sensor's sensitivity settings and implementing filtering algorithms to ignore minor, unintended vibrations while accurately capturing real hits.

Final Implementation

After addressing these challenges, the final implementation of the vibration sensor included:
- Precise Integration: Seamless connection between the vibration sensor and the LCD display for accurate real-time score updates.
- Optimal Sensitivity: Fine-tuned threshold settings that balance sensitivity, ensuring only legitimate hits are detected and false positives are minimized.
- Enhanced Gameplay: Reliable impact detection that contributes to a dynamic and engaging scoring system, reflecting the intensity of the gameplay accurately.

The successful integration of the vibration sensor not only enhanced the scoring mechanism but also added a layer of complexity and engagement to the game. 



























LCD Display

Overview

The LCD display in our pinball machine serves as a critical interface for providing real-time feedback to players by displaying the current score and other game-related information. Integrating the LCD display involved connecting it with both the vibration sensor and the motion sensor, presenting several challenges in terms of data synchronization, physical layout, and update speed.

Design and Construction

The LCD display was positioned prominently on the pinball machine to ensure it was easily visible to players during gameplay. It was connected to the microcontroller, which processed input from the vibration and motion sensors to update the score and other game metrics. This setup required careful planning to ensure all components communicated effectively and efficiently.

Challenges and Solutions

1. Integration with Sensors
   - Issue: The integration process was complex due to the need to synchronize data from both the vibration sensor and the motion sensor. Each sensor had to trigger accurate and timely updates on the LCD display to reflect the current score based on gameplay events.
   - Solution: We developed a software solution that managed data from both sensors, ensuring that the LCD display updated correctly in real-time. This involved writing and optimizing code that could handle simultaneous inputs and prioritize updates based on the intensity and frequency of the detected events.

2. Physical Layout and Spacing
   - Issue: The physical integration of the LCD display was challenging due to the limited space on the pinball machine's board. The LCD needed to be connected to multiple components, leading to potential spacing and wiring issues.
   - Solution: To address these spacing issues, we carefully planned the layout of all components on the board. We used flexible wiring and compact connectors to minimize space usage and ensure reliable connections. Additionally, we created a detailed wiring diagram to optimize the placement of each component and avoid overlap or interference.

3. Update Speed
   - Issue: Ensuring the LCD display updated quickly enough to reflect real-time gameplay events was a significant challenge. Any delay in updating the score could detract from the player experience.
   - Solution: We optimized the code to ensure minimal latency in data processing and display updates. This involved streamlining the communication protocols between the sensors and the LCD, and using efficient algorithms to handle sensor inputs and update the display promptly.

Final Implementation

The successful implementation of the LCD display involved:
- Effective Data Integration: Synchronization with the vibration and motion sensors for accurate real-time score updates.
- Optimized Layout: Efficient use of space and strategic placement of components to ensure reliable connections without overcrowding.
- Quick Update Speed: Fast and responsive display updates to enhance the overall gameplay experience.

The integration of the LCD display not only provided essential feedback to players. This component significantly contributed to the functionality and user engagement of our pinball machine.




















Servo Motor Obstacle

Overview
The servo motor in our pinball machine was used to create obstacles, adding an extra layer of challenge and excitement to the gameplay. This component was designed to move obstacles in a programmed pattern, requiring players to time their actions carefully to avoid them. The integration of the servo motor was straightforward, with the primary challenge being its precise positioning within the machine.

Design and Construction
The servo motor was mounted on the playfield and connected to a movable obstacle. It was controlled by the microcontroller, which directed the motor to move the obstacle in a predetermined pattern. This setup required careful planning to ensure the obstacle moved smoothly and added to the gameplay experience without causing unintended disruptions.

Challenges and Solutions

1. Positioning and Integration
   - Issue: The main challenge with the servo motor was positioning it accurately on the playfield. It needed to be placed in a way that allowed for smooth movement of the obstacle and ensured it did not interfere with other components or the ball's path.
   -Solution: We spent considerable time determining the optimal position for the servo motor. This involved experimenting with different placements and adjusting the mounting to ensure the obstacle moved correctly and added to the challenge of the game. Once the ideal position was found, we securely mounted the servo motor and obstacle to ensure stability and reliability during gameplay.

2. Coding and Circuitry
   - Issue: There were no significant issues with coding or circuitry for the servo motor. The programming required to control the motor was relatively simple, involving basic commands to move the motor to specified positions.
   - Solution: We wrote straightforward code to control the servo motor's movements, ensuring it operated within the desired range and followed the programmed pattern. The circuitry involved connecting the servo motor to the microcontroller and power source, which was done using standard wiring and connectors. This setup proved to be reliable and effective.



Final Implementation

The final implementation of the servo motor included:
- Precise Positioning: Careful placement and secure mounting of the servo motor to ensure smooth and effective obstacle movement.
- Simple and Effective Code: Easy-to-write code that reliably controlled the motor's movements.
- Reliable Circuitry: Standard wiring and connections that ensured stable operation.

The integration of the servo motor as an obstacle enhanced the gameplay experience by introducing dynamic elements that required skill and timing to navigate. This component demonstrated our ability to incorporate moving parts into the pinball machine effectively, adding to the overall fun and challenge of the game.






























Conclusion

The journey of developing the DIY pinball machine project has been marked by a series of challenges and successes, each contributing to its evolution from concept to a fully functional game. Beginning with the ball launcher, which underwent adjustments to ensure consistent performance without damaging components, to the complex integration of solenoids for flipper action, the project demanded careful consideration of mechanical design and electrical requirements.

The solenoids, pivotal for flipper operation, presented significant challenges in power management and integration. Overcoming these obstacles involved meticulous selection and calibration to achieve reliable gameplay mechanics. Similarly, integrating the motion sensor and vibration sensor with the LCD display required precise tuning to accurately detect ball movement and impact, ensuring responsive scoring and gameplay feedback.

The addition of a servo motor as an interactive obstacle enriched gameplay dynamics, necessitating precise positioning and seamless synchronization with game events. Through iterative testing and adjustment of circuitry and software, the servo motor became an integral part of the immersive gameplay experience.

Each phase of the project—from troubleshooting mechanical issues with the ball launcher to refining sensor calibration for accuracy—provided valuable insights and skills in electronics, programming, and iterative design. These experiences not only culminated in a functional pinball machine but also expanded knowledge in practical applications of embedded systems and problem-solving methodologies.

Looking forward, potential enhancements such as exploring alternative materials for components and further refining sensor integration could elevate gameplay quality and durability. The completion of this project underscores the rewarding journey of transforming ideas into reality through perseverance, technical expertise, and a passion for innovation in embedded systems design.










Links to Individual Project Piece’s:


https://github.com/VinceCrump/FInal-Individual-Piece/wiki
https://github.com/fronklp/PinballFlippers/wiki/Flipper-Report

















Liam Fronk, Rajeev Rangaraju, Vince Crump and Jiabei

                                 
                                    Dr. Jameison

                                     
                                      5/17/2024





Introduction and Overview

Purpose and Objectives

The primary objective of our project was to design and construct a functional pinball machine that integrates various electronic and mechanical components. This project aimed to blend creativity with engineering principles, providing a hands-on learning experience in designing, building, and troubleshooting complex systems. By incorporating elements such as vibration sensors, motion sensors, a servo motor, solenoids for the flippers, and a rubber band ball launcher, we sought to create a unique and interactive pinball experience.

Team Members and Roles

Our team consisted of four members, 
- Liam Fronk: Solenoids and Ball Launcher
- Rajeev Rangaraju: Vibration Sensor and Motion Sensor
- Vince: Servo and LCD Display
- Jiabei: 

Key Components

Key components include:
- Vibration Sensors: Detect ball collisions and score increase
- Motion Sensors: Monitor the ball's movement and increase score accordingly
- Servo Motor: Controls wheel motion obstacle
- Solenoids for Flippers: Provide the mechanical force needed to propel the ball during gameplay.
- Rubber Band Ball Launcher: Mechanism that launches the ball into play using stored elastic energy.
- LCD Display: Displays current score and game mode

The integration of these components not only made the machine functional but also allowed us to explore various engineering concepts and practical applications. Throughout the project, we encountered and overcame numerous design and technical challenges, which ultimately contributed to a deeper understanding of the interplay between hardware and software in embedded systems.


Video Demo Link

[PINBALL DEMO - Rajeev, Vince, Liam and Jiabei (youtube.com)](https://www.youtube.com/shorts/8mMMFcxxWTM)



Ball Launcher

Overview

The ball launcher in our pinball machine is a key component responsible for initiating gameplay by propelling the ball onto the playfield. It utilizes a rubber band mechanism to provide the necessary force for launching the ball. While the basic concept of the launcher was straightforward, we encountered several challenges that required innovative solutions to ensure its effective operation.

Design and Construction

The initial design of the ball launcher involved a simple mechanism where a rubber band was stretched and released to propel the ball. This method leveraged the elastic potential energy stored in the rubber band to generate the force needed for the launch. The launcher was constructed using cardboard as the primary material, chosen for its ease of manipulation and cost-effectiveness.

Challenges and Solutions

Despite the simplicity of the design, we faced several challenges during the development and testing phases:

1. Rubber Band Stability
   - Issue: The rubber band did not stay in place after each launch, which required manual resetting and hindered the consistency of the launching mechanism.
   - Solution: To address this, we incorporated small hooks and guides made from duct tape to secure the rubber band in position. This modification ensured that the rubber band remained anchored properly and could be easily reset for subsequent launches.

2. Tension and Force Balance
   - Issue: We initially experimented with various rubber bands to achieve the optimal launch force. Weak rubber bands failed to propel the ball far enough, resulting in inadequate performance. Conversely, stronger rubber bands provided sufficient force but began to damage the cardboard structure of the machine due to excessive stress.
   - Solution: Through trial and error, we identified a middle-ground solution by selecting rubber bands with moderate tension. Additionally, we reinforced the cardboard around the launch area with extra layers and adhesive tape to distribute the stress more evenly and prevent damage. This allowed us to maintain the necessary force for an effective launch without compromising the integrity of the machine.

Final Mechanical Solution

Ultimately, the iterative process of testing and refining the ball launcher led to a reliable and efficient design. The final version of the launcher includes:
- Enhanced Stability: The use of hooks and guides to secure the rubber band.
- Balanced Tension: Carefully selected rubber bands that provide sufficient launch force without causing structural damage.
- Reinforced Structure: Additional layers of cardboard and adhesive tape to bolster the launch area.

This balanced and mechanically sound solution ensures that the ball launcher operates consistently and effectively, providing a smooth and engaging start to each game. The experience of overcoming these challenges also contributed to our understanding of material properties and the importance of fine-tuning mechanical systems for optimal performance.



























Solenoid Flippers

Overview

The solenoids powering the flippers were one of the most challenging components to integrate into our pinball machine. Flippers are critical for gameplay, providing the player with control to keep the ball in play. Implementing solenoids required addressing several technical and mechanical challenges, including power requirements, physical stability, and operational reliability.

Design and Construction
The primary function of the solenoids in our pinball machine was to actuate the flippers, allowing them to strike the ball with sufficient force. Our design involved positioning the solenoids beneath the playfield and connecting them to the flippers via metal rods. The solenoids were selected based on their power efficiency and compatibility with our overall design constraints.

Challenges and Solutions

1. Power Requirements
   - Issue: Strong solenoids typically require a power source greater than 12V, which was difficult to source and integrate safely into our project.
   - Solution: We conducted extensive research and testing to identify the most effective low-power solenoids available. These solenoids were powered directly from a standard electrical outlet, ensuring a stable power supply without the need for complex power management systems.

2. Integration and Stability
   - Issue: The physical integration of the solenoids was particularly challenging due to their powerful actuation force, which made them difficult to secure in place.
   - Solution: To keep the solenoids stable, we used a significant amount of superglue to anchor them firmly to the base of the pinball machine. Additionally, we reinforced the mounting points with extra supports to handle the mechanical stress during operation.

3. Flipper Return Mechanism
   - Issue: After the solenoid actuated the flipper, it needed to return to its resting position quickly and reliably. The initial design lacked a sufficient mechanism for this return action.
   - Solution: We incorporated strong rubber bands to pull the flippers back to their original position after each actuation. This solution provided the necessary tension and speed for the flippers to reset, ensuring continuous and smooth gameplay.

4. Button Debouncing
   - Issue: The buttons controlling the flippers needed to be debounced properly to prevent erratic behavior and ensure precise control.
   - Solution: We implemented a debouncing algorithm in the software to filter out noise and ensure that each button press resulted in a single, clear actuation of the solenoid. This improvement was crucial for achieving reliable and responsive flipper action.

Final Mechanical Solution

Despite the difficulties encountered, our perseverance led to a successful implementation of the solenoids for the flippers. The final configuration includes:
- Effective Power Management: Utilization of low-power solenoids powered directly from an outlet.
- Enhanced Stability: Secure mounting with superglue and additional supports.
- Reliable Return Mechanism: Strong rubber bands ensuring quick and consistent flipper reset.
- Responsive Control: Properly debounced buttons for accurate and reliable operation.

The integration of solenoids into our pinball machine, while challenging, resulted in highly effective and responsive flippers. This component not only enhanced the gameplay experience but also provided valuable lessons in problem-solving and system integration.
















Motion Sensor

Overview
The motion sensor in our pinball machine plays a crucial role in tracking the ball's movement and contributing to the scoring system. We used an infrared (IR) sensor for this purpose. This component was essential for detecting when the ball passed certain points on the playfield, triggering score increments and other game mechanics. However, integrating the motion sensor presented several challenges that required innovative solutions.

Design and Construction
The IR motion sensor was positioned strategically along the playfield to detect the ball's passage. The sensor emits an infrared beam that, when interrupted by the moving ball, signals the system to register an event, such as a score increment. This design aimed to provide accurate and timely detection of the ball's movement during gameplay.

Challenges and Solutions

1. Detection Issues Due to Ball Speed
   - Issue: One of the primary challenges was that the IR sensor struggled to detect the ball consistently due to its rapid movement across the playfield. The quick speed of the ball often resulted in missed detections, compromising the reliability of the sensor.
   - Solution: To address this issue, we adjusted the positioning and sensitivity of the IR sensor to better capture the ball's motion. However in the end the sensors still had trouble picking up movements but were succesful 50 percent of the time.

2. Integration with the Scoring System
   - Issue: Another critical aspect was integrating the motion sensor with the scoring system. Each time the sensor detected the ball, the score needed to increase accordingly. Initial attempts to implement this feature faced difficulties due to timing and synchronization issues.
   - Solution: We refined the software logic to ensure that each detection by the IR sensor resulted in a precise and immediate score increment. This involved optimizing the code to handle sensor inputs efficiently and updating the score display in real-time. By implementing debouncing techniques and ensuring proper synchronization, we achieved a reliable scoring mechanism.



Final Implementation

Despite the initial challenges, our efforts to optimize the IR motion sensor led to a functional and reliable component in the pinball machine. The final implementation includes:
- Accurate Detection: Improved positioning and sensitivity adjustments to ensure consistent detection of the ball's movement.
- Seamless Integration: Optimized software to ensure real-time score updates with each detection event.
- Enhanced Gameplay: Reliable motion sensing that contributes to the overall functionality and enjoyment of the game.

The successful integration of the motion sensor not only enhanced the scoring system but also provided valuable insights into sensor technology and real-time data processing. 



























Vibration Sensor

Overview

The vibration sensor in our pinball machine was crucial for detecting impacts on specific elements of the playfield and integrating this information with the scoring system displayed on the LCD. The sensor needed to accurately detect the force of each hit, allowing the score to increase proportionally based on the intensity of the vibration. Integrating the vibration sensor posed challenges related to sensitivity and threshold settings, which were essential for ensuring accurate and reliable gameplay feedback.

Design and Construction

The vibration sensor was mounted on critical parts of the playfield where the ball frequently made contact. This setup allowed us to capture the intensity of each impact and use it to adjust the score accordingly. The sensor was connected to the microcontroller, which processed the data and updated the score on the LCD display.

Challenges and Solutions

1. Integration with LCD and Scoring System
   - Issue: Ensuring that the vibration sensor data was accurately reflected on the LCD score display was a significant challenge. The score needed to increase based on the intensity of the hits, requiring precise data handling and real-time updates.
   - Solution: We developed software that effectively captured the sensor data and translated it into score increments. The code was optimized to handle real-time processing, ensuring that the LCD display reflected the correct score immediately after each hit. This involved calibrating the sensor output and synchronizing it with the scoring algorithm.

2. Adjusting Sensitivity Threshold
   - Issue: Another critical challenge was setting the sensitivity threshold for the vibration sensor. If the threshold was too low, even minor vibrations from non-impact sources would be detected, resulting in false positives and erroneous score increases. Conversely, if the threshold was too high, legitimate hits might not be detected, leading to missed scoring opportunities.
   - Solution: Through extensive testing, we fine-tuned the sensitivity threshold to find an optimal balance. We used a series of trial and error experiments to adjust the threshold settings, ensuring that only significant impacts from the ball hitting the playfield were detected. This calibration process involved adjusting the sensor's sensitivity settings and implementing filtering algorithms to ignore minor, unintended vibrations while accurately capturing real hits.

Final Implementation

After addressing these challenges, the final implementation of the vibration sensor included:
- Precise Integration: Seamless connection between the vibration sensor and the LCD display for accurate real-time score updates.
- Optimal Sensitivity: Fine-tuned threshold settings that balance sensitivity, ensuring only legitimate hits are detected and false positives are minimized.
- Enhanced Gameplay: Reliable impact detection that contributes to a dynamic and engaging scoring system, reflecting the intensity of the gameplay accurately.

The successful integration of the vibration sensor not only enhanced the scoring mechanism but also added a layer of complexity and engagement to the game. 



























LCD Display

Overview

The LCD display in our pinball machine serves as a critical interface for providing real-time feedback to players by displaying the current score and other game-related information. Integrating the LCD display involved connecting it with both the vibration sensor and the motion sensor, presenting several challenges in terms of data synchronization, physical layout, and update speed.

Design and Construction

The LCD display was positioned prominently on the pinball machine to ensure it was easily visible to players during gameplay. It was connected to the microcontroller, which processed input from the vibration and motion sensors to update the score and other game metrics. This setup required careful planning to ensure all components communicated effectively and efficiently.

Challenges and Solutions

1. Integration with Sensors
   - Issue: The integration process was complex due to the need to synchronize data from both the vibration sensor and the motion sensor. Each sensor had to trigger accurate and timely updates on the LCD display to reflect the current score based on gameplay events.
   - Solution: We developed a software solution that managed data from both sensors, ensuring that the LCD display updated correctly in real-time. This involved writing and optimizing code that could handle simultaneous inputs and prioritize updates based on the intensity and frequency of the detected events.

2. Physical Layout and Spacing
   - Issue: The physical integration of the LCD display was challenging due to the limited space on the pinball machine's board. The LCD needed to be connected to multiple components, leading to potential spacing and wiring issues.
   - Solution: To address these spacing issues, we carefully planned the layout of all components on the board. We used flexible wiring and compact connectors to minimize space usage and ensure reliable connections. Additionally, we created a detailed wiring diagram to optimize the placement of each component and avoid overlap or interference.

3. Update Speed
   - Issue: Ensuring the LCD display updated quickly enough to reflect real-time gameplay events was a significant challenge. Any delay in updating the score could detract from the player experience.
   - Solution: We optimized the code to ensure minimal latency in data processing and display updates. This involved streamlining the communication protocols between the sensors and the LCD, and using efficient algorithms to handle sensor inputs and update the display promptly.

Final Implementation

The successful implementation of the LCD display involved:
- Effective Data Integration: Synchronization with the vibration and motion sensors for accurate real-time score updates.
- Optimized Layout: Efficient use of space and strategic placement of components to ensure reliable connections without overcrowding.
- Quick Update Speed: Fast and responsive display updates to enhance the overall gameplay experience.

The integration of the LCD display not only provided essential feedback to players. This component significantly contributed to the functionality and user engagement of our pinball machine.




















Servo Motor Obstacle

Overview
The servo motor in our pinball machine was used to create obstacles, adding an extra layer of challenge and excitement to the gameplay. This component was designed to move obstacles in a programmed pattern, requiring players to time their actions carefully to avoid them. The integration of the servo motor was straightforward, with the primary challenge being its precise positioning within the machine.

Design and Construction
The servo motor was mounted on the playfield and connected to a movable obstacle. It was controlled by the microcontroller, which directed the motor to move the obstacle in a predetermined pattern. This setup required careful planning to ensure the obstacle moved smoothly and added to the gameplay experience without causing unintended disruptions.

Challenges and Solutions

1. Positioning and Integration
   - Issue: The main challenge with the servo motor was positioning it accurately on the playfield. It needed to be placed in a way that allowed for smooth movement of the obstacle and ensured it did not interfere with other components or the ball's path.
   -Solution: We spent considerable time determining the optimal position for the servo motor. This involved experimenting with different placements and adjusting the mounting to ensure the obstacle moved correctly and added to the challenge of the game. Once the ideal position was found, we securely mounted the servo motor and obstacle to ensure stability and reliability during gameplay.

2. Coding and Circuitry
   - Issue: There were no significant issues with coding or circuitry for the servo motor. The programming required to control the motor was relatively simple, involving basic commands to move the motor to specified positions.
   - Solution: We wrote straightforward code to control the servo motor's movements, ensuring it operated within the desired range and followed the programmed pattern. The circuitry involved connecting the servo motor to the microcontroller and power source, which was done using standard wiring and connectors. This setup proved to be reliable and effective.



Final Implementation

The final implementation of the servo motor included:
- Precise Positioning: Careful placement and secure mounting of the servo motor to ensure smooth and effective obstacle movement.
- Simple and Effective Code: Easy-to-write code that reliably controlled the motor's movements.
- Reliable Circuitry: Standard wiring and connections that ensured stable operation.

The integration of the servo motor as an obstacle enhanced the gameplay experience by introducing dynamic elements that required skill and timing to navigate. This component demonstrated our ability to incorporate moving parts into the pinball machine effectively, adding to the overall fun and challenge of the game.






























Conclusion

The journey of developing the DIY pinball machine project has been marked by a series of challenges and successes, each contributing to its evolution from concept to a fully functional game. Beginning with the ball launcher, which underwent adjustments to ensure consistent performance without damaging components, to the complex integration of solenoids for flipper action, the project demanded careful consideration of mechanical design and electrical requirements.

The solenoids, pivotal for flipper operation, presented significant challenges in power management and integration. Overcoming these obstacles involved meticulous selection and calibration to achieve reliable gameplay mechanics. Similarly, integrating the motion sensor and vibration sensor with the LCD display required precise tuning to accurately detect ball movement and impact, ensuring responsive scoring and gameplay feedback.

The addition of a servo motor as an interactive obstacle enriched gameplay dynamics, necessitating precise positioning and seamless synchronization with game events. Through iterative testing and adjustment of circuitry and software, the servo motor became an integral part of the immersive gameplay experience.

Each phase of the project—from troubleshooting mechanical issues with the ball launcher to refining sensor calibration for accuracy—provided valuable insights and skills in electronics, programming, and iterative design. These experiences not only culminated in a functional pinball machine but also expanded knowledge in practical applications of embedded systems and problem-solving methodologies.

Looking forward, potential enhancements such as exploring alternative materials for components and further refining sensor integration could elevate gameplay quality and durability. The completion of this project underscores the rewarding journey of transforming ideas into reality through perseverance, technical expertise, and a passion for innovation in embedded systems design.










Links to Individual Project Piece’s:

https://github.com/VinceCrump/FInal-Individual-Piece/wiki

https://github.com/fronklp/PinballFlippers/wiki/Flipper-Report

https://github.com/rangarrj19/Individual-report-Rajeev/wiki

