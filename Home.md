![](https://upsc609.files.wordpress.com/2017/02/upsc.png)

# UPSC (Unleash The Power of SIM Card)

## Overview
Today, SIM card is only used as a secure service provider either through Over the Air (OTA) platforms for mobile signature, or as a smart card for NFC services. There is also SIM Alliance’s “Open Mobile API” standard describing how to reach SIM card, however the interface is hard to use and provides a more generic approach rather than being practical. 

The UPSC project will provide easy-to-use frameworks to application and service providers by hiding the challenges of SIM card usage.

For instance; in order to send a symmetric encryption command to SIM card, the mobile application developer should access to the sim card, select the applet and prepare the APDU(Application Protocol data Unit) message to be sent to SIM card. On the other hand, the UPSC framework after being initialized, provides simple security related methods that the application developer is already familiar with. These methods include not only encryption, decryption and sign functions but also generation of symmetric and asymmetric keys. 

## Achieved Results
Below figure shows the main deliverables of UPSC framework and their relations to each other.  Each deliverable embeds following technological innovations introduced by the project;

1. A server side architecture which includes downloading of crypto algorithms and secure keys to SIM card without the knowledge of the GSM operator.

2. A SIM card framework architecture where crypto algorithms can be called from terminal applications. Since the capabilities of SIM cards might differ, the registry application on the SIM card should have the capability to inform the terminal framework about the crypto functions that it can provide. 

3. An intelligent terminal framework which decides whether to reach SIM card directly through SIM card framework or OTA depending on the capabilities of the terminal. 

4. Enhancement of security mechanisms of E-services mostly in finance and authentication services.

![](https://upsc609.files.wordpress.com/2017/02/untitled.png)