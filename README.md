# Monish MR

I build Python backends for scheduling and event processing. Two questions show up across my projects: what happens when a request arrives twice, and how can a service tell whether work actually finished?

## Selected work

**ClinicFlow** · Python, FastAPI, PostgreSQL  
A WhatsApp conversation can book, move, or cancel an appointment. The interesting part is the handoff from a message to a database transaction: the booking service has to check who owns the appointment and whether the doctor is still available. [Booking implementation](https://github.com/monish0705/clinic_automation/blob/main/app/services/appointment_service.py) · [Appointment tests](https://github.com/monish0705/clinic_automation/blob/main/tests/test_appointment.py)

**Stream Guard** · Kafka, Python, FastAPI  
A transaction-monitoring pipeline that sends events through a fraud scoring service and surfaces flagged transactions for review. Reviewer feedback feeds the model retraining workflow. [Repository](https://github.com/monish0705/ML-stream_guard)

**SonicBridge** · Python, digital signal processing  
An experiment in sending data between devices through sound. It encodes data as tones and uses packet framing, checksums, and acknowledgements to tell whether a message arrived intact. [Repository](https://github.com/monish0705/Sound_Bridge) · [Demo](https://sonicbridge-acoustic-link.vercel.app/)

[LinkedIn](https://www.linkedin.com/in/monishraj-tearlake/)
