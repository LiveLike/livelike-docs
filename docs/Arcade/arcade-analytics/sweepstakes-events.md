---
title: Sweepstakes Events
deprecated: false
hidden: false
metadata:
  robots: index
---
Below is a list of analytics events triggered in Sweepstakes, along with their details.

### **Event List**

| **Event Name** | **Event Trigger Condition** | **Event Properties** *(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics))* | **Event Description** |
| :--- | :--- | :--- | :--- |
| **session\_start** | When the user starts a web session. | — | Marks the beginning of a session. |
| **session\_stop** | When the user exits the web session. | `duration` (in seconds) | Tracks the total session length. |
| **view\_sweepstake** | When the user views the sweepstake details or landing screen. | — | Tracks views of the sweepstake details or landing screen. |
| **click\_join\_sweepstake** | When the user clicks the Join / Participate button on any screen. | `source` (home, popup, banner) | Tracks the start of participation. |
| **extra\_entry\_earned** | When the user earns an extra entry after a qualifying action (e.g. email submission, referral). | `source` (free, reward\_points, quest, mini\_games, custom\_action) | Tracks extra entries earned. |
| **view\_sweepstake\_result** | When the user views the result or winner announcement screen. | — | Tracks result views. |
| **game\_completed** | After the user successfully enters the sweepstake. | — | Captures successful participation. |
