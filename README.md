# Monish MR

I build software for decisions that depend on timely data, from comparing crop markets to finding an available appointment. My systems projects explore how data moves between services and devices.

## Selected work

**SAMAY** · React, TypeScript, FastAPI  
A bilingual planning tool for farmers deciding when and where to sell a crop. It compares mandi prices and lets farmers weigh selling now against waiting, taking cash needs and price uncertainty into account. [Repository](https://github.com/monish0705/samay_colossus) · [Demo](https://samay-colossus.vercel.app/)

**ClinicFlow** · Python, FastAPI, PostgreSQL  
A WhatsApp conversation can book, move, or cancel an appointment. The interesting part is the handoff from a message to a database transaction: the booking service has to check who owns the appointment and whether the doctor is still available. [Booking implementation](https://github.com/monish0705/clinic_automation/blob/main/app/services/appointment_service.py) · [Appointment tests](https://github.com/monish0705/clinic_automation/blob/main/tests/test_appointment.py)

**SonicBridge** · Python, digital signal processing  
An experiment in sending data between devices through sound. It encodes data as tones and uses packet framing, checksums, and acknowledgements to tell whether a message arrived intact. [Repository](https://github.com/monish0705/Sound_Bridge) · [Demo](https://sonicbridge-acoustic-link.vercel.app/)

**Stream Guard** · Kafka, Python, FastAPI  
A transaction-monitoring pipeline that sends events through a fraud scoring service and surfaces flagged transactions for review. Reviewer feedback feeds the model retraining workflow. [Repository](https://github.com/monish0705/ML-stream_guard)

[LinkedIn](https://www.linkedin.com/in/monishraj-tearlake/)
