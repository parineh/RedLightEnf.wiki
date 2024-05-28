# Emergency Lane Violation Detection System in Tunnel

# Technical Specifications of the System:

## 1. System Overview:
The "Emergency Lane Violation Detection System" implemented in the Niayesh Tunnel is a sophisticated monitoring solution designed to ensure the integrity of emergency lanes. This system comprises three high-definition cameras strategically positioned throughout the tunnel, a central processing computer, and advanced communication equipment to facilitate real-time data transmission and analysis.


![Intersection view_Whole system](https://github.com/parineh/RedLightEnf/assets/88362316/fbe9cf06-b482-4a19-92fc-67815dd7219a)


![Electrical](https://github.com/parineh/RedLightEnf/assets/88362316/4efc8ee1-a734-4f8b-9b8c-c8bcde0ea176)

![Electrical](https://github.com/parineh/RedLightEnf/assets/88362316/f9d54f8c-9700-4ac1-99d8-96c4b7c3ec8e)

### 1.1 Cameras:
The cameras capture live video streams at a frame rate of 10 frames per second (fps), with the capability to adjust up to 75 fps or reduce as needed for optimal performance. These cameras monitor designated pathways, and the captured footage is transmitted via network cables to installed switches. Subsequently, the data is conveyed to the tunnel's traffic control room and the central computer of Mahya Company through optical fiber connections, ensuring high-speed and reliable data transfer.

### 1.2 Computer:
The video streams sent to the tunnel’s control room are processed by an industrial-grade computer equipped with Mahya ITS's "Emergency Lane Monitoring Software." This software employs advanced license plate recognition (LPR) technology rather than motion detection algorithms. It continuously monitors the emergency lane and, upon detecting a vehicle encroachment into predefined zones within the graphical interface, captures the vehicle's image and extracts the license plate number. This ensures precise identification and documentation of violations.

## 2. System Hardware:
The hardware infrastructure of the system is composed of several key components, including cameras, lenses, a central computer, and communication devices:

### 2.1 Cameras:
The cameras utilized are of the acA780-75gm model, renowned for their high resolution and reliability. Detailed specifications of these cameras are provided separately.




### 2.2 Lenses:
The system employs Varifocal lenses with a variable focal length ranging from 12mm to 36mm, manufactured by Azure, a leading company specializing in megapixel lens production. These lenses offer superior image clarity and adaptability to various monitoring scenarios.

### 2.3 Housing:
The camera housings are equipped with infrared (IR) projectors, which supply the necessary invisible light for the IR cameras to effectively capture vehicle license plates even in low-light conditions.

### 2.4 Computer:
The central processing unit is an industrial computer featuring a multi-core Intel Core i5 processor, 4GB of RAM, and appropriate graphics and network interface cards. This robust configuration ensures efficient image processing. After processing, the extracted data and images are transmitted to the relevant authorities for further action.

### 2.5 Communication Equipment:
To ensure seamless connectivity, CAT6 network cables are employed to link the cameras to the switches. From the switches to the tunnel control center, optical fiber cables are used to guarantee high-speed data transfer. Finally, from the control center switch to the central computer, appropriate CAT6 network cables are utilized to maintain consistent and reliable communication.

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
