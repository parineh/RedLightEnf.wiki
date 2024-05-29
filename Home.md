# Redlight Violation Detection 

## Technical Specifications of the System:

## 1. System Overview:
The "Redlight Violation Detection and Enforcement" implemented at more than 30 intersections is a sophisticated monitoring solution designed to ensure the safety of road users. This system comprises three high-definition cameras strategically positioned at the intersection, a central processing computer, and advanced communication equipment to facilitate real-time data transmission and analysis.


![Intersection view_Whole system](https://github.com/parineh/RedLightEnf/assets/88362316/ccd8265b-1253-40b1-bf97-ff86d38d3dcc)


The wiring diagram of the intersection is prepared for the in-field implementation

![image](https://github.com/parineh/RedLightEnf/assets/88362316/94b2f826-c5e5-4e4f-bc83-1e829dd1c463)



The system includes several components installed on a DA-type traffic pole (D), ensuring accurate detection and documentation of violations.

## Components and Functionality:

### Traffic Signal Head Status Reading:
Traffic Signal Head (H): The status of the traffic signal head is continuously monitored.
Auxiliary Electrical Circuit (I/O Board) (C): Located within Box (C), this board reads the status of the traffic signal head and relays this information to the processing unit.

### Cameras and Power Supplies:
Mono Color Camera Chrome (ANPR Camera): This camera is used for Automatic Number Plate Recognition (ANPR) to capture the license plate of violating vehicles.
Color Camera: This camera records the offense, providing a visual record of the incident.
Infra-Red Projectors (E): These projectors ensure clear visibility of license plates under various lighting conditions.
Power Supplies (F-G): These provide the necessary power to the cameras and other electronic components.

### Installation on Traffic Pole:
All cameras, projectors, and power supplies are securely mounted on a DA-type traffic pole (D).

## Operation Process:

### Monitoring Traffic Signal:
The status of the traffic signal head (H) is read by the I/O board located in Box (C). This board continuously monitors the traffic signal and sends the status information to the image processing software.

### Violation Detection:
When the traffic signal head is red, the system is primed to detect any vehicle crossing the stop line. If a car passes over the stop line while the signal is red, the image processing software installed on the PC inside Box (C) identifies the violation.

### Capturing and Recording the Violation:
Upon detecting a violation, the system captures images of the offending vehicle using both the ANPR camera and the color camera.
The license plate number is extracted by the ANPR camera and stored in the data bank.
The color camera records a broader view of the offense, providing contextual evidence of the violation.

## Data Storage and Retrieval:

Data Bank: All captured images and license plate numbers are securely stored in the data bank. This data can be retrieved for further processing, enforcement actions, or evidence in case of disputes.

![Intersection view](https://github.com/parineh/RedLightEnf/assets/88362316/227b2c5b-8751-45b3-9c14-491cc0c94b36)


![Electrical](https://github.com/parineh/RedLightEnf/assets/88362316/4efc8ee1-a734-4f8b-9b8c-c8bcde0ea176)



### 1.1 Cameras:
The cameras capture live video streams at a frame rate of 10 frames per second (fps), with the capability to adjust up to 75 fps or reduce as needed for optimal performance. These cameras monitor designated pathways, and the captured footage is transmitted via network cables to installed switches. Subsequently, the data is conveyed to the tunnel's traffic control room and the central computer of Mahya Company through optical fiber connections, ensuring high-speed and reliable data transfer.


### 1.2 Computer:
The video streams sent to the PC are processed by an industrial-grade computer equipped with Mahya ITS's "Redlight Enforcement System". This software employs advanced license plate recognition (LPR) technology rather than motion detection algorithms. It continuously monitors the region defined in the software and, upon detecting a vehicle's encroachment into predefined zones within the graphical interface, captures the vehicle's image and extracts the license plate number. This ensures precise identification and documentation of violations.

## 2. System Hardware:
The hardware infrastructure of the system is composed of several key components, including cameras, lenses, a central computer, and communication devices:

### 2.1 Cameras:
The cameras utilized are of the acA780-75gm model, renowned for their high resolution and reliability. Detailed specifications of these cameras are provided separately.



![334027881-a538f504-c11d-4122-84fb-d2df4766d576](https://github.com/parineh/RedLightEnf/assets/88362316/90b543d4-4ab7-4969-9cfb-86d29c9b7cf0)

(© to Basler company)

![image](https://github.com/parineh/RedLightEnf/assets/88362316/3967d612-b595-4803-a3d8-933d137eb27b)

(© to Basler company)


### 2.2 Lenses:
During the R&D phase, we provided a document about the important concepts in selecting the lenses for traffic applications. Also, we produced another document on how to select the most appropriate lense based on the parameters like the distance from the subject, the type of the sensor of the camera, and the width required to cover. Aiming to buy the lenses just once for various intersections, we selected varifocal lenses with a variable focal length ranging from 12mm to 36mm, manufactured by Azure and Computar, leading companies specializing in megapixel lens production. These lenses offer superior image clarity and adaptability to various monitoring scenarios.

![image](https://github.com/parineh/RedLightEnf/assets/88362316/e81684c4-0bbe-4674-8b82-7d39a29a9db5)

![image](https://github.com/parineh/RedLightEnf/assets/88362316/eafa5cbd-1e19-49de-8712-cf16ccce7a11)

![image](https://github.com/parineh/RedLightEnf/assets/88362316/58909760-d22e-4ff4-853c-2910ed47227b)


### 2.3 Infra-Red Projectors:
The infrared (IR) projectors supply the necessary invisible light for IR cameras to effectively capture vehicle license plates even in low-light conditions. 

![image](https://github.com/parineh/RedLightEnf/assets/88362316/32ab2b16-fbbf-4798-8fe2-cee84e4f8a62)

(© to Raytec company)

### 2.4 Computer:
The central processing unit is an industrial computer featuring a multi-core Intel Core i5 processor, 4GB of RAM, and appropriate graphics and network interface cards. This robust configuration ensures efficient image processing. After processing, the extracted data and images are transmitted to the relevant authorities for further action.

### 2.5 Communication Equipment:
To ensure seamless connectivity, CAT6 network cables are employed to link the cameras to the switches. From the central switch to the central computer, appropriate CAT6 network cables are utilized to maintain consistent and reliable communication. Through this link, the PC receives seamless video frames from the camera and can control the camera using the API integrated to the software.

![image](https://github.com/parineh/RedLightEnf/assets/88362316/05524544-70af-481d-8d96-c21f16edcfa6)

(© to EtherWan company)


### 2.6 I/O Board:
I/O board has two main tasks:
1) To read the traffic signal head status and convert it to serial data and USB to be read by the computer, so that the cars are captured only when the light red.
2) When the software detects a car, the PC sends a request to activate the strobe light. The I/O board immediately triggers the strobe light. The suitable time gap is obtained in a trial/error, by writing a code specifically designed for it, as shown in the images below:

![04-Flasher Camera Del=3](https://github.com/parineh/RedLightEnf/assets/88362316/d4089512-927d-46c2-9aa9-3282e2bebe46)
![05-Flasher Camera Del=4](https://github.com/parineh/RedLightEnf/assets/88362316/442cc219-40e4-435c-a0cd-c92bee922f29)
![06-Flasher Camera Del=5](https://github.com/parineh/RedLightEnf/assets/88362316/49d4fe37-c212-4053-9054-67e5699bd1ec)
![07-Flasher Camera Del=6](https://github.com/parineh/RedLightEnf/assets/88362316/e74b0d71-5362-45cc-a93a-665711d80a69)
![06-Flasher Camera Del=5_with paper](https://github.com/parineh/RedLightEnf/assets/88362316/22d3ca1b-5fb0-49db-86a9-70852f533701)
![08-Flasher Camera Del=7](https://github.com/parineh/RedLightEnf/assets/88362316/2153799e-958a-4ac2-996e-2c19f3f2395f)




## 3. Software Features:
The system incorporates sophisticated license plate recognition software, developed by local experts. This software continuously monitors the video feeds from the cameras, immediately detects any violations, extracts the license plate numbers, annotates them on the corresponding images, and securely stores each image. The system then transmits these annotated images to the relevant authorities, ensuring timely and accurate reporting of infractions.

## 4. Software Configuration:
The preparation and configuration of the software for emergency lane control involve several critical steps:
- Integrating the cameras with the software.
- Defining necessary parameters for the cameras, such as frame rate settings.
- Graphically delineating the emergency lane areas within the software interface.
- Configuring additional parameters such as image storage locations, image retention periods, and other relevant settings.

## 5. Sample Images of Violating Vehicles:
Sample images of vehicles that have violated the emergency lane rules will be provided to illustrate the system’s capability in capturing and documenting such incidents effectively.

This comprehensive and technologically advanced system ensures the strict enforcement of emergency lane regulations, thereby enhancing overall tunnel safety and compliance.
