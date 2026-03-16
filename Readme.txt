================================================================================
       AI-BASED UNDERWATER REMOTELY OPERATED VEHICLE (ROV)
           FOR SURVEILLANCE AND INSPECTION
                    README FILE
================================================================================

Project Title    : AI-Based Underwater Remotely Operated Vehicle (ROV) 
                   for Surveillance and Inspection
Project Type     : Mega Project (6th Semester - Artificial Intelligence and Machine Learning)
Academic Year    : 2025-2026
College          : K.K.Wagh Polytechnic, Nashik
Department       : Artificial Intelligence and Machine Learning

================================================================================
                     AUTHOR / DEVELOPER DETAILS
================================================================================

Developed By:
  1. Vaibhav Eknath Bhusare   (Team Lead / Hardware & Electronics)  
  2. Aarya Tukaram Nagapure   (Documentation Lead)
  3. Rida Zahir Khan          (Research & Software Developer)

Project Guide:
  Mr. H.M. Gaikwad           (Faculty Guide)

================================================================================
                        PROJECT DESCRIPTION
================================================================================

This project presents the design, development, and implementation of an 
AI-Based Underwater Remotely Operated Vehicle (ROV) for performing surveillance 
and inspection tasks in underwater environments.

The ROV is a tethered underwater robot that can be remotely controlled from the 
surface using a joystick or computer interface. It is equipped with a Raspberry 
Pi 4 Model B as the main onboard computer for running AI-based image processing 
tasks, and a Pixhawk 2.4.8 flight controller (running ArduSub firmware) for 
managing motor control, stabilization, and navigation.

The system uses the MAVLink (Micro Air Vehicle Link) communication protocol 
for reliable data exchange between the Raspberry Pi and the flight controller 
over a serial connection. A tether cable connects the ROV to the surface 
control station, providing power and data connectivity.

Key features of the project include:
  - Real-time underwater video surveillance
  - AI-based object detection using OpenCV on Raspberry Pi
  - Stable 6-DOF (Degrees of Freedom) underwater movement control
  - Multi-thruster configuration for precise maneuverability
  - Ground control via Cockpit (web-based) or QGroundControl software
  - BlueOS operating system for Raspberry Pi (based on Linux ARM)
  - Custom power distribution system using lithium-ion batteries (4S config)
  - Watertight enclosure design with 3D-printed components

================================================================================
                     PROJECT DIRECTORY STRUCTURE
================================================================================

The project is organized into the following main folders:

  AI-Based-Underwater-Drone-project/
  |
  |-- Mechanical/
  |   |-- 3D_Designs/           -> STL files for all 3D-printed parts
  |   |   |-- 18650-2600mah-25a-battery/
  |   |   |-- A2212 1000kv BLDC STL/
  |   |   |-- BMS-4s-40a-60a STL files/
  |   |   |-- DSY D2826 1000kv STL files/
  |   |   |-- LM2596 step down Convertor STL file/
  |   |   |-- PDB/
  |   |   |-- Pixhawk 2.4.8v1 Flight Controller STL files/
  |   |   |-- RC Boat 3 Blade Propeller STL file/
  |   |   |-- ROV Design Draft v1/
  |   |   |-- Raspberry Pi 4B STL files/
  |   |   |-- gx-16-connector-10-pins/
  |   |   |-- mini-360-mp2307 STL files/
  |   |   |-- quadcopter motor Reference part/
  |   |-- Calculations/         -> Engineering calculations documents
  |   |   |-- DOC1_Algorithms_Mathematics.docx
  |   |   |-- DOC2_Power_Management.docx
  |   |   |-- DOC3_Data_Flow_Architecture.docx
  |   |   |-- DOC4_Design_BOM_Testing_Safety.docx
  |   |-- Assembly_Manual/      -> Reference images for ROV assembly
  |
  |-- Electronic/
  |   |-- Circuit_Diagrams/     -> Wiring diagrams and schematics
  |   |   |-- Overall Connection.jpg
  |   |   |-- 20 pins ATX Connector.jpg
  |   |   |-- Raspberry Pi 4 Pinout.pdf
  |   |-- Component_List/       -> Bill of Materials (BOM) spreadsheets
  |   |   |-- Bill-of-Materials.xlsx
  |   |-- PCB_Design/           -> PCB layout files (future scope)
  |
  |-- Software/
  |   |-- raspberry_pi/         -> BlueOS operating system for Raspberry Pi
  |   |   |-- BlueOS-master/    -> BlueOS source code
  |   |   |-- BlueOS-raspberry-linux-arm-v7-bullseye-pi4.zip (OS Image)
  |   |-- flight_controller/    -> ArduSub firmware file
  |   |   |-- ardusub.apj       -> Firmware binary for Pixhawk controller
  |   |-- communication/        -> MAVLink communication test scripts
  |   |   |-- Mavlink Test Code/
  |   |       |-- mavlink1.py   -> Python script to test MAVLink connection
  |   |-- gui_interface/        -> GUI interface (under development)
  |   |-- Cockpit/              -> Cockpit ground control software installer
  |   |   |-- Cockpit-win-x64-1.17.0.exe
  |   |-- Flowchart/            -> Software architecture flowchart
  |       |-- Software flow-chart.png
  |
  |-- Certificate/              -> Completion certificates of team members
  |-- Joural Paper/             -> Published research paper and certificates
  |-- Project Video/            -> Demonstration videos of the ROV
  |-- Report_AI-Based-Underwater-ROV.pdf  -> Full project report

================================================================================
               HARDWARE REQUIREMENTS (COMPONENTS NEEDED)
================================================================================

To build this ROV, you will need the following hardware components:

  1.  Raspberry Pi 4 Model B (4GB/8GB RAM)
  2.  Pixhawk 2.4.8 Flight Controller
  3.  BLDC Motors (A2212 1000KV or DSY D2826 1000KV) x 6
  4.  Electronic Speed Controllers (ESC) - 30A x 6
  5.  RC Boat 3-Blade Propellers x 6
  6.  Power Distribution Board (PDB)
  7.  18650 Lithium-Ion Batteries (2600mAh, 25A) - 4S Configuration
  8.  BMS (Battery Management System) - 4S 40A/60A
  9.  LM2596 / Mini-360 MP2307 Step-Down DC-DC Converter
  10. GX-16 Connector (10-pin) for tether cable
  11. 20-pin ATX Power Connector
  12. MicroSD Card (32GB or higher, Class 10)
  13. USB Joystick / Gamepad Controller
  14. Ethernet Cable (Cat6) for tether data connection
  15. Waterproof Enclosure / Acrylic Tube
  16. Epoxy, O-rings, Cable Glands for sealing
  17. 3D Printer (for printing ROV structural parts)
  18. Soldering Iron, Multimeter, Heat Shrink Tubes

================================================================================
               SOFTWARE REQUIREMENTS (TOOLS NEEDED)
================================================================================

Install the following software on your computer before starting:

  1.  Python 3.8 or higher
      Download: https://www.python.org/downloads/

  2.  pip (Python Package Manager) - comes with Python
      Verify: Open Command Prompt and type: pip --version

  3.  pymavlink (MAVLink library for Python)
      Install: pip install pymavlink

  4.  OpenCV for Python (Computer Vision Library)
      Install: pip install opencv-python

  5.  Cockpit Ground Control Software (included in project)
      Location: Software/Cockpit/Cockpit-win-x64-1.17.0.exe
      OR use QGroundControl:
      Download: https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html

  6.  Balena Etcher or Raspberry Pi Imager
      (For flashing BlueOS image to MicroSD card)
      Download Etcher: https://www.balena.io/etcher/
      Download RPi Imager: https://www.raspberrypi.com/software/

  7.  3D Printing Software (for printing ROV parts)
      Option A: Ultimaker Cura - https://ultimaker.com/software/ultimaker-cura/
      Option B: PrusaSlicer - https://www.prusa3d.com/page/prusaslicer_424/

  8.  CAD Software (for viewing/modifying 3D designs)
      Option A: Autodesk Fusion 360 - https://www.autodesk.com/products/fusion-360/
      Option B: SolidWorks

  9.  Git (Version Control)
      Download: https://git-scm.com/downloads

  10. Arduino IDE (optional, for ESC calibration)
      Download: https://www.arduino.cc/en/software

================================================================================
         STEP-BY-STEP INSTALLATION AND EXECUTION GUIDE
================================================================================

Please follow these steps carefully in the given order to set up and run 
the AI-Based Underwater ROV project.

------------------------------------------------------------------------
STEP 1: Clone or Download the Project Repository
------------------------------------------------------------------------

  Option A - Using Git:
    1. Open Command Prompt or Terminal.
    2. Navigate to the folder where you want to download the project.
    3. Run the following command:
       git clone https://github.com/VaibhavBhusworke/AI-Based-Underwater-Drone-project.git
    4. Wait for the download to complete.

  Option B - Manual Download:
    1. Go to the GitHub repository page.
    2. Click on the green "Code" button.
    3. Select "Download ZIP".
    4. Extract the ZIP file to your desired location.

------------------------------------------------------------------------
STEP 2: 3D Print the Mechanical Parts
------------------------------------------------------------------------

  1. Open the "Mechanical/3D_Designs/" folder in the project.
  2. You will find STL files for each component organized in subfolders.
  3. Open each STL file in your 3D printing software (Cura/PrusaSlicer).
  4. Configure the following print settings:
     - Layer Height : 0.2mm (standard quality)
     - Infill       : 40-60% (for structural strength)
     - Material     : PLA or PETG (PETG preferred for water resistance)
     - Supports     : Enable where necessary
  5. Print all the parts one by one.
  6. After printing, sand and clean the parts for smooth assembly.

  IMPORTANT: Refer to the "Mechanical/Assembly_Manual/" folder for 
  reference images showing how the parts fit together.

------------------------------------------------------------------------
STEP 3: Assemble the Electronic Components
------------------------------------------------------------------------

  1. Open the "Electronic/Circuit_Diagrams/" folder.
  2. Study the "Overall Connection.jpg" diagram carefully.
     This shows how all electronic components are connected together.
  3. Connect components as follows:
     a. Connect 6 BLDC motors to 6 ESCs (refer to motor wiring).
     b. Connect all 6 ESCs to the Power Distribution Board (PDB).
     c. Connect the PDB to the battery pack through the BMS.
     d. Connect ESC signal wires to the Pixhawk flight controller.
     e. Connect the Raspberry Pi 4 to the Pixhawk via USB serial cable.
     f. Use the "Raspberry Pi 4 Pinout.pdf" for GPIO reference.
     g. Connect the step-down converter (LM2596) to power the Pi from PDB.
     h. Connect the tether cable using GX-16 connector.
  4. Open "Electronic/Component_List/Bill-of-Materials.xlsx" for the 
     complete list of components with specifications and quantities.

  WARNING: Always verify polarity before connecting power. Wrong 
  polarity can permanently damage the Pixhawk, Raspberry Pi, and ESCs.

------------------------------------------------------------------------
STEP 4: Flash BlueOS onto the Raspberry Pi MicroSD Card
------------------------------------------------------------------------

  1. Insert a MicroSD card (32GB or larger) into your computer.
  2. Open Balena Etcher or Raspberry Pi Imager.
  3. Select the BlueOS image file located at:
     Software/raspberry_pi/BlueOS-raspberry-linux-arm-v7-bullseye-pi4.zip
  4. Select your MicroSD card as the target drive.
  5. Click "Flash" and wait for the process to complete.
  6. Safely eject the MicroSD card after flashing.
  7. Insert the flashed MicroSD card into the Raspberry Pi 4.

  NOTE: BlueOS is a specialized Linux-based operating system designed for 
  underwater ROV applications. It comes pre-configured with ArduSub 
  companion software, web-based interface, and MAVLink support.

------------------------------------------------------------------------
STEP 5: Flash ArduSub Firmware onto the Pixhawk Flight Controller
------------------------------------------------------------------------

  1. Connect the Pixhawk 2.4.8 to your computer via USB cable.
  2. Open QGroundControl software on your computer.
  3. Go to Vehicle Setup > Firmware.
  4. Select "ArduPilot" as the firmware type.
  5. Select "ArduSub" from the vehicle type options.
  6. If online, QGroundControl will automatically download the latest 
     ArduSub firmware. If offline, use the firmware file provided at:
     Software/flight_controller/ardusub.apj
  7. Click "Flash" and wait for the firmware upload to complete.
  8. The Pixhawk will restart automatically after flashing.

------------------------------------------------------------------------
STEP 6: Configure the Motor and Thruster Settings
------------------------------------------------------------------------

  1. Open QGroundControl or Cockpit after the Pixhawk is connected.
  2. Go to Vehicle Setup > Frame.
  3. Select the appropriate ROV frame configuration 
     (e.g., BlueROV2 Heavy or custom 6-thruster setup).
  4. Go to Motor Setup and test each motor direction.
  5. Reverse any motors that are spinning in the wrong direction.
  6. Calibrate ESCs if required (follow ArduSub documentation).
  7. Check the BLHeli configuration file at:
     Electronic/BLHeli_Thrustor1 - A_H_25 - Rev. 16.7 - Multi_250630.ini

------------------------------------------------------------------------
STEP 7: Connect the Tether Cable and Set Up Network
------------------------------------------------------------------------

  1. Connect one end of the Ethernet cable (Cat6) to the Raspberry Pi.
  2. Route the cable through the GX-16 tether connector.
  3. Connect the other end to your laptop/computer.
  4. Configure your computer's Ethernet adapter:
     - IP Address    : 192.168.2.1
     - Subnet Mask   : 255.255.255.0
     - Gateway       : Leave blank
  5. The Raspberry Pi running BlueOS will have the IP: 192.168.2.2

------------------------------------------------------------------------
STEP 8: Power On and Access the ROV
------------------------------------------------------------------------

  1. Double-check all wiring connections before powering on.
  2. Connect the battery to the PDB through the BMS.
  3. Wait for the Raspberry Pi to boot up (takes about 30-60 seconds).
  4. On your computer, open a web browser.
  5. Type the following address in the browser:
     http://192.168.2.2
  6. The BlueOS web interface will open, showing system status.
  7. From BlueOS, you can access Cockpit or QGroundControl.

------------------------------------------------------------------------
STEP 9: Install and Open Cockpit Ground Control Software
------------------------------------------------------------------------

  Option A - Install Cockpit Desktop Application:
    1. Navigate to: Software/Cockpit/
    2. Run "Cockpit-win-x64-1.17.0.exe" to install Cockpit.
    3. Follow the installation wizard.
    4. Open Cockpit from the Start Menu or Desktop shortcut.
    5. Connect to the ROV at address: 192.168.2.2

  Option B - Use Cockpit via Web Browser:
    1. Open your web browser.
    2. Go to: http://192.168.2.2
    3. Click on "Cockpit" from the BlueOS sidebar.
    4. The Cockpit interface will load in your browser.

------------------------------------------------------------------------
STEP 10: Connect the Joystick and Test Movement
------------------------------------------------------------------------

  1. Connect a USB joystick or gamepad to your computer.
  2. Open Cockpit or QGroundControl.
  3. Go to Joystick settings and configure the button mappings.
  4. Arm the vehicle (ensure you are in a safe testing environment).
  5. Test each thruster direction and speed control.
  6. Verify all 6 motors are responding correctly.

------------------------------------------------------------------------
STEP 11: Test MAVLink Communication (Optional - For Developers)
------------------------------------------------------------------------

  1. Open Command Prompt or Terminal.
  2. Navigate to the project directory:
     cd Software/communication/Mavlink Test Code/
  3. Install the required Python library:
     pip install pymavlink
  4. Run the MAVLink test script:
     python mavlink1.py
  5. If successful, you will see the message:
     "Heartbeat from system (system X component X)"
  6. This confirms that the Raspberry Pi and Pixhawk are communicating 
     properly via the MAVLink protocol.

------------------------------------------------------------------------
STEP 12: Deploy the ROV in Water
------------------------------------------------------------------------

  1. Perform a final check of all watertight seals (O-rings, epoxy, 
     cable glands) before immersing the ROV in water.
  2. Test the ROV in a controlled environment first (pool or tank).
  3. Slowly lower the ROV into the water while monitoring the Cockpit 
     interface for any anomalies.
  4. Use the joystick to navigate the ROV.
  5. Monitor the live camera feed for underwater surveillance.
  6. Record video/photos as needed for inspection tasks.

================================================================================
                 CALCULATION DOCUMENTS DESCRIPTION
================================================================================

The following engineering documents are available in the 
"Mechanical/Calculations/" folder:

  1. DOC1_Algorithms_Mathematics.docx
     -> Contains mathematical algorithms used for ROV control, 
        including PID controller equations and path planning formulas.

  2. DOC2_Power_Management.docx
     -> Contains power consumption calculations, battery capacity 
        estimation, and power distribution analysis.

  3. DOC3_Data_Flow_Architecture.docx
     -> Describes the data flow between Raspberry Pi, Pixhawk, 
        and the ground control station using MAVLink protocol.

  4. DOC4_Design_BOM_Testing_Safety.docx
     -> Contains ROV design specifications, Bill of Materials summary, 
        testing procedures, and safety guidelines.

================================================================================
                     PUBLISHED RESEARCH PAPER
================================================================================

Title    : AI-Based Underwater Remotely Operated Vehicle (ROV) for 
           Surveillance and Inspection
Authors  : Vaibhav Bhusare, Aarya Nagapure, Rida Khan
Guide    : Mr. H.M. Gaikwad
File     : Joural Paper/Published_Research_Paper_AI-Based-ROV.pdf

The research paper has been published and certificates of publication 
have been issued to all team members and the project guide. These 
certificates are available in the "Joural Paper/" folder.

================================================================================
                     TECHNOLOGIES USED
================================================================================

  Hardware Technologies:
  ----------------------
  - Raspberry Pi 4 Model B       (Onboard Computer)
  - Pixhawk 2.4.8                (Flight Controller)
  - A2212 / DSY D2826 1000KV     (BLDC Motors)
  - 30A ESC                      (Electronic Speed Controller)
  - 18650 Li-Ion Battery 4S      (Power Source)
  - BMS 4S 40A/60A               (Battery Management System)
  - LM2596 / Mini-360 MP2307     (DC-DC Step-Down Converter)
  - GX-16 10-Pin Connector       (Tether Connector)

  Software Technologies:
  ----------------------
  - ArduSub Firmware              (Flight Controller Firmware)
  - BlueOS                        (Raspberry Pi Operating System)
  - MAVLink Protocol              (Communication Protocol)
  - pymavlink                     (Python MAVLink Library)
  - Python 3.x                    (Programming Language)
  - OpenCV                        (Computer Vision Library)
  - Cockpit / QGroundControl      (Ground Control Software)
  
  Design & Manufacturing Tools:
  -----------------------------
  - SolidWorks / Fusion 360       (3D CAD Design)
  - Cura / PrusaSlicer            (3D Printing Slicer)
  - KiCAD / Eagle                 (PCB Design Tool)

================================================================================
                       TROUBLESHOOTING
================================================================================

  Problem: Cannot connect to BlueOS web interface
  Solution: 
    - Check Ethernet cable connection between Pi and computer.
    - Ensure your computer's IP is set to 192.168.2.1.
    - Try pinging 192.168.2.2 from Command Prompt: ping 192.168.2.2.
    - Wait 60 seconds after power-on for BlueOS to fully boot.

  Problem: Pixhawk not detected in QGroundControl
  Solution:
    - Try a different USB cable (some cables are charge-only).
    - Install the correct Pixhawk USB driver.
    - Check if ArduSub firmware is properly flashed.

  Problem: MAVLink test script not working
  Solution:
    - Ensure pymavlink is installed: pip install pymavlink
    - Check the connection string in mavlink1.py.
    - Verify Raspberry Pi and Pixhawk are connected via USB serial.

  Problem: Motors not spinning
  Solution:
    - Check ESC-to-motor wiring connections.
    - Verify the vehicle is armed in Cockpit/QGroundControl.
    - Check battery voltage and BMS status.
    - Re-calibrate ESCs if needed.

  Problem: Water leaking into the enclosure
  Solution:
    - Inspect all O-rings for damage and proper seating.
    - Re-apply marine-grade epoxy on all joints.
    - Tighten cable glands on the tether connector.
    - NEVER deploy without proper leak testing first.

================================================================================
                          LICENSE
================================================================================

This project is open-source and free to use under the MIT License.

You are free to:
  - Use this project for educational, personal, or commercial purposes.
  - Modify and redistribute the project with proper attribution.

For full license terms, see the LICENSE file in the repository.

================================================================================
                     CONTACT INFORMATION
================================================================================

For any queries, suggestions, or collaboration requests, please contact:

  Name     : Vaibhav Eknath Bhusare (Project Lead)
  Email    : vaibhavbhusare@example.com
  GitHub   : https://github.com/VaibhavBhusworke

================================================================================
                        ACKNOWLEDGMENT
================================================================================

We sincerely thank our project guide Mr. H.M. Gaikwad for his valuable 
guidance and support throughout this project. We also extend our gratitude 
to Savitribai Phule Pune University and our college for providing the 
resources and opportunity to work on this mega project.

================================================================================
         (c) 2025-2026 | AI-Based Underwater ROV Project Team
                    All Rights Reserved
================================================================================
