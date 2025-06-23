
![Design of AetherVanda](https://github.com/user-attachments/assets/b25613e7-6593-43f8-9d39-6afb9f10e561)


The basic flow is like followings: 
* Device Module is responsible for identifying the SDR, RTL-SDR, HackRf, etc.
> * The module is also responsible for configuring the device. 
* Live Spectrum module plots live spectrum of the RX stream.
* Anomaly Detection module takes the result of live spectrum into consideration, together with other signal features as inputs to an trained anomaly detection AI engine to provide live jamming, spoofing, interference detection.
* Multipath Profiling module detects signal distortions or delays indicating urban multipath.
* Signal Decoding module decodes the satellites signals to retrieve the live satellite information.
* Navigation module calculates the user's live position/route path by considering the identified abnormal signals and multipath signals.
* Data Export module is responsible for exporting live data, including raw I/Q samples, decoded satellite information/RINEX, user live position, etc.