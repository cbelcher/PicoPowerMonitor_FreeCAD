# PicoPowerMonitor_FreeCAD
PicoPowerMonitor 3D Printable Case


# Pico Power Monitor KiCad Files


These are the 3D Printable enclosure files for the PicoPowerMonitor.  Modeled using FreeCAD version 1.1.1.  Fully parametric, multi-body design.

If you're a FreeCAD user, I've included all the files you need to mod to your hearts content.  The rest of you guys, I've exported the ready to print .3mf and .step files to load into your slicer of choice.  Anyone need them in a different format I'll try to accommodate.

## Project is broken up into 4 sub-projects.

  - FreeCAD 3D Printed Case Design.  This Repo
    
  - KiCAD Custom PCB Design - (Direct line [here](https://github.com/cbelcher/PicoPowerMonitor_KiCad))

	- PCBWay Shared Projects (Direct link [here](https://www.pcbway.com/project/shareproject/Pico_Power_Monitor_e0ff12c4.html))

  - PicoPowerMonitor - This is the Windows 11 application, completely optional.  The PicoPowerMonitor can and does run without this application.
  
	- Repo: /PicoPowerMonitor (Direct link [here](https://github.com/cbelcher/PicoPowerMonitor))
 
  - MicroPhython code to drive the hardware side of things.
		    
    - Repo: /RP2040PowerMonitor  (Direct link [here](https://github.com/cbelcher/RP2040PowerMonitor})
        This is the project that runs on the RP2040-Zero.  Current MicroPython firmware 1.28.
      

## CAD Rendered Images

- Front Top Right, Lid On
<p align="center">
<img width="1441" height="1101" alt="Screenshot 2026-06-22 07 48 24" src="https://github.com/user-attachments/assets/ac3c2524-27d2-4415-8532-2f706a00f44e" />
</p>


- Front Top Left, Lid Off
<p align="center">
<img width="1391" height="1000" alt="Screenshot 2026-06-22 07 47 33" src="https://github.com/user-attachments/assets/aaa4406a-216c-47a4-80be-cc8b5dd27d1c" />
</p>


- Top Right Rear - Lid On
<p align="center">
<img width="1421" height="1039" alt="Screenshot 2026-06-22 07 51 16" src="https://github.com/user-attachments/assets/28c7df37-c48d-42a8-92cb-0341400395b2" />
</p>

## 3D Printed on my Prusa CORE One +

- Top with OLED Mounted
<p align="center">
<img width="4032" height="3024" alt="Top 3D Print" src="https://github.com/user-attachments/assets/177d200a-e17b-49df-b403-eb2600d305cf" />
</p>

- Right Rear
<p align="center">
<img width="4032" height="3024" alt="Right Rear 3D Print" src="https://github.com/user-attachments/assets/793319d0-6214-4f0f-b9ff-5e757216b74c" />
</p>

- Lid Opened
<p align="center">
<img width="4032" height="3024" alt="Lid Open 3D Print" src="https://github.com/user-attachments/assets/0095e3e2-65fe-4dbf-903a-a820a0028d89" />
</p>

- PCB Mounted
<p align="center">
<img width="4032" height="3024" alt="IMG_2817" src="https://github.com/user-attachments/assets/64388c82-8351-41a0-88cb-55cc1cb2f68c" />
</p>


- Printed using PLA, 0.4mm nozzle, and 0.20mm layer height, 15% infill.  No supports are required.


## Key Features

- Completely modeled from scratch.  Started with the technical drawings of the OLED display and modeled that.  Then created a fully enclosed lid following the fine contours of the OLED's bezel.

- Lid is secured to the base using 8 - 5 x 2mm magnets.

- Features 2 - 4 mm Female banana jacks at the industry standard 19mm pitch, this is for the connection to the device under test.  2 more on the right side for connection to the power supply.

- Around back is a momentary SPST button used to trigger an interrupt on the microcontroller if an over current event is tripped and resets the system.

- Also on the back is the access panel to the USB Type-C receptacle.


## Parts you'll need to complete this build.

- 400Pcs Small magnets - [US Amazon link](https://www.amazon.com/dp/B0CDLF9K2Z)  $13 USD

- 10Pcs 4mm Banana Jack Female Panel Mount - [US Amazon link](https://www.amazon.com/dp/B07C7WG23G) $10 USD

- M3 Heat Set threaded inserts - [US Amazon link](https://www.amazon.com/dp/B0CS6VZYL8))	$9 USB

- AITRIP 2PCS 2.4" 2.42 inch 128x64 OLED LCD Display - [US Amazon link](https://www.amazon.com/dp/B0G384SJ9V))	$22 USD

- 20Pcs Momentary SPST button N/O - [US Amazon link](https://www.amazon.com/dp/B07BD2D96W) $10 USD

- PCB see PicoPowerMonitor_KiCad repo to export the gerber files and have anyone vendor make it for you.  Other option is just use the PCBWay Shared Projects link above.  [PicoPowerMonitor_KiCad](https://github.com/cbelcher/PicoPowerMonitor_KiCad))

- PCB BOM in a that repo in a .csv.

## License

This project is licensed under the MIT License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.

## Acknowledgments
* Josef Prusa and the PRUSA Research team for the incredible CORE One + {Prusa3d}(https://www.prusa3d.com/category/prusa-core-one-l/))
* KiCad.org for their amazing open-source CAD software.  [FreeCad.org](https://freecad.org))


