# Task 4 – Acceptance Criteria

## 4.1 Introduction

Acceptance criteria define the conditions that a user story must satisfy before it can be considered complete.

The Given / When / Then format is used to describe expected application behaviour.

## 4.2 Booking User Story – US04

**User Story:**

As a patient, I want to book an appointment so that I can consult a doctor.

### Scenario 1 – Successful Appointment Booking

- **Given:** The patient is logged into the application and selects an available doctor and appointment slot.
- **When:** The patient confirms the booking.
- **Then:** The system should create the appointment and display a booking confirmation.

### Scenario 2 – Slot Already Taken

- **Given:** The patient selects an appointment slot that has already been booked by another patient.
- **When:** The patient attempts to confirm the booking.
- **Then:** The system should display a message stating that the slot is no longer available and ask the patient to select another slot.

### Scenario 3 – Missing Appointment Details

- **Given:** The patient has not selected all required appointment details.
- **When:** The patient attempts to confirm the booking.
- **Then:** The system should display validation messages and prevent the booking.

### Scenario 4 – Booking Confirmation Notification

- **Given:** The appointment has been successfully booked.
- **When:** The booking process is completed.
- **Then:** The system should send a confirmation notification containing the doctor name, appointment date and time.

## 4.3 Cancellation User Story – US07

**User Story:**

As a patient with a confirmed appointment, I want to cancel my appointment so that the reserved slot becomes available to other patients.

### Scenario 1 – Successful Cancellation

- **Given:** The patient has an existing confirmed appointment.
- **When:** The patient selects the cancel option and confirms the cancellation.
- **Then:** The system should cancel the appointment and update its status to Cancelled.

### Scenario 2 – Cancellation Confirmation

- **Given:** The patient has requested cancellation of an appointment.
- **When:** The patient confirms the cancellation.
- **Then:** The system should display a cancellation confirmation message.

### Scenario 3 – Appointment Does Not Exist

- **Given:** The patient attempts to cancel an appointment that does not exist.
- **When:** The patient submits the cancellation request.
- **Then:** The system should display an appropriate error message.

### Scenario 4 – Already Cancelled Appointment

- **Given:** The appointment has already been cancelled.
- **When:** The patient attempts to cancel it again.
- **Then:** The system should inform the patient that the appointment is already cancelled.

### Scenario 5 – Cancelled Slot Becomes Available

- **Given:** The patient has a confirmed appointment.
- **When:** The patient successfully cancels the appointment.
- **Then:** The system should release the appointment slot so that another patient can book it, provided the slot is still within the booking period.

## Conclusion

Acceptance criteria have been defined for appointment booking and cancellation using the Given / When / Then format. These scenarios cover successful operations, validation failures and important edge cases.