# Redlight Enforcement System

## Technical Specifications of the System:

## 1. System Overview:
The "Redlight Violation Detection and Enforcement" implemented at more than 30 intersections is a sophisticated monitoring solution designed to ensure the safety of road users. This system comprises three high-definition cameras strategically positioned at the intersection, a central processing computer, and advanced communication equipment to facilitate real-time data transmission and analysis.


![Intersection view_Whole system](https://github.com/parineh/RedLightEnf/assets/88362316/ccd8265b-1253-40b1-bf97-ff86d38d3dcc)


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

![Electrical](https://github.com/parineh/RedLightEnf/assets/88362316/4efc8ee1-a734-4f8b-9b8c-c8bcde0ea176)

The wiring diagram of the intersection is prepared for the in-field implementation

![image](https://github.com/parineh/RedLightEnf/assets/88362316/94b2f826-c5e5-4e4f-bc83-1e829dd1c463)

The distance between each traffic pole to the stopline is presented here:

![Intersection view](https://github.com/parineh/RedLightEnf/assets/88362316/227b2c5b-8751-45b3-9c14-491cc0c94b36)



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
The preparation and configuration of the software for redlight running offense involves several critical steps:
- Integrating the cameras with the software.
- Defining the necessary parameters for the cameras, such as frame rate settings.
- Graphically defining the stop line areas within the software interface.
- Configuring additional parameters such as image storage locations, image retention periods, and other relevant settings.

## 5. Sample Images of Violating Vehicles:
Sample images of vehicles that have passed the redlight will be provided to illustrate the system’s capability in capturing and documenting such incidents effectively. This approach ensures strict enforcement of redlight offense, thereby enhancing overall traffic safety and compliance.

Here, the images of completed and installed redlight enforcement system on some of the sites are presented:

## Site 1:
![IMG_0647](https://github.com/parineh/RedLightEnf/assets/88362316/32341ebc-45cc-42d0-ab01-5536d86eb7b5)
![IMG_0648](https://github.com/parineh/RedLightEnf/assets/88362316/40a677c8-aa06-4a63-8d32-7f114b080486)
![IMG_0649](https://github.com/parineh/RedLightEnf/assets/88362316/c23ca64b-7661-410e-a36c-c35d6bec5273)
![IMG_0650](https://github.com/parineh/RedLightEnf/assets/88362316/800401cc-e3eb-4160-9284-0368436afe56)
![PAKNEJAD-SARV-1](https://github.com/parineh/RedLightEnf/assets/88362316/f35af4a9-d093-427e-9765-f5ced78ffb7a)
![PAKNEJAD-SARV-OV](https://github.com/parineh/RedLightEnf/assets/88362316/231a2f57-dbb2-4af9-833c-6022b44a0bb5)


## Site 2:
![IMG_0627](https://github.com/parineh/RedLightEnf/assets/88362316/589a66f1-c02f-49e0-9a13-4fbed4a55689)
![IMG_0628](https://github.com/parineh/RedLightEnf/assets/88362316/c71871c0-1f9f-40ae-ab83-62696fab4cdf)
![IMG_0629](https://github.com/parineh/RedLightEnf/assets/88362316/0c3fd0aa-e8ae-4160-95b4-fd4273c4ab2f)
![IMG_0631](https://github.com/parineh/RedLightEnf/assets/88362316/848435f1-d1f6-4c23-921a-22aeac6ba993)
![m-sadeghie_OV](https://github.com/parineh/RedLightEnf/assets/88362316/a80bcae1-591d-4278-88c9-f637092c5337)


## Site 3:
![IMG_0662](https://github.com/parineh/RedLightEnf/assets/88362316/51a7c13b-dea0-4a6c-83f9-3d46622c55c9)
![IMG_0664](https://github.com/parineh/RedLightEnf/assets/88362316/84da3b4e-ffe8-4ce0-a595-257c90b74b41)
![IMG_0665](https://github.com/parineh/RedLightEnf/assets/88362316/33c2ca95-721f-441f-a03a-2d49fc97b33a)
![IMG_0661](https://github.com/parineh/RedLightEnf/assets/88362316/1577db78-67e7-47cd-b6b3-197059d172ba)

## Site 4:
![IMG_0645](https://github.com/parineh/RedLightEnf/assets/88362316/4f8b111e-0548-4e95-a765-fe71dcb27183)
![ashrafi-marzadaran_OV](https://github.com/parineh/RedLightEnf/assets/88362316/c7e364b9-03e6-4ced-af6b-0c6ee8449691)
![IMG_0640](https://github.com/parineh/RedLightEnf/assets/88362316/d43c5061-4c3b-4c57-b93c-742068a43395)
![IMG_0641](https://github.com/parineh/RedLightEnf/assets/88362316/b89cbde4-9088-44ed-96f6-0e7d72e42a13)
![IMG_0642](https://github.com/parineh/RedLightEnf/assets/88362316/10a1cd49-9d36-4d7f-9280-1e6d75a7632f)


# Sample images captured by installed systems:
## Group 1:


## Group 2:
![L100_M_2_0_91_07_29_12_12_41_86B749_77](https://github.com/parineh/RedLightEnf/assets/88362316/d10d0f5d-2606-479b-9fb4-135a1515dbc2)
![L100_M_2_0_91_07_29_12_49_35_33S382_28](https://github.com/parineh/RedLightEnf/assets/88362316/c06cc05f-aaf2-48df-b407-8939d25e686c)
![L100_M_2_2_91_07_29_12_13_03_19X461_33](https://github.com/parineh/RedLightEnf/assets/88362316/6971cba7-4d49-47f1-9fbe-420f9bd843e5)
![L100_M_1_0_91_07_29_13_05_25_56B851_44](https://github.com/parineh/RedLightEnf/assets/88362316/33fecf2f-788c-4c3b-b678-6cfc28513b67)
![L100_M_1_1_91_07_29_13_58_25_86C266_55](
![L100_M_1_0_91_07_29_13_29_40_59T249_21](https://github.com/parineh/RedLightEnf/assets/88362316/ec9b5e96-4a39-4b08-a071-2a1dddefc32d)

https://github.com/parineh/RedLightEnf/assets/88362316/fbf3e536-b42c-45ec-bb0b-cc0ebe1d7aa2)

![L100_M_1_0_91_07_29_13_05_25_56B851_44](https://github.com/parineh/RedLightEnf/assets/88362316/7529addf-5f1c-40f4-8b5a-a55964844132)

