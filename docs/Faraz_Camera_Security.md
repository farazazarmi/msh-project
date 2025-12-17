# Faraz Azarmi (200201928) — Camera + Security System

## Low-Level Requirements (LLRs)
- LLR-C1: CameraDevice shall implement motionDetection().
- LLR-C2: Motion detection must notify observers (Observer pattern).
- LLR-C3: Security workflow: Camera → Alarm → Lights → Police.
- LLR-C4: Alarm must have trigger/stop functions.
- LLR-C5: All alerts must be logged.
- LLR-C6: Camera can be toggled ON/OFF.

## Design Summary
This module provides the security layer of the MSH system.
A Camera device detects motion and notifies a SecurityObserver (Observer-style).
The SecurityObserver triggers a security response sequence:
1) Trigger Alarm
2) Turn ON Lights
3) Simulate calling the police (console output + log)

## Key Classes / Files
- src/Camera.h / src/Camera.cpp
- src/SecurityObserver.h / src/SecurityObserver.cpp
- src/Alarm.h / src/Alarm.cpp
- src/Logger.h / src/Logger.cpp
- src/MSHController.* (integration, logging)

