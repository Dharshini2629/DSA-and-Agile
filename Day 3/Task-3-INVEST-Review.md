# Task 3 – INVEST Principle Review

## 3.1 Introduction

INVEST is a set of six principles used to evaluate the quality of user stories in Agile development.

INVEST stands for:

1. **Independent:** Stories should be developed independently wherever possible.
2. **Negotiable:** Stories should allow discussion and changes.
3. **Valuable:** Stories should provide value to the customer.
4. **Estimable:** Stories should be clear enough to estimate the effort.
5. **Small:** Stories should be manageable within a sprint.
6. **Testable:** Stories should have clear conditions to verify completion.

## 3.2 Review of User Stories

| Story ID | User Story | INVEST Review | Result |
|---|---|---|---|
| US01 | Patient registration and login | Independent, valuable and testable. | Pass |
| US02 | Search doctors by speciality | Independent and testable. | Pass |
| US03 | View available appointment slots | Independent and testable. | Pass |
| US04 | Book an appointment | Valuable and testable with clear booking conditions. | Pass |
| US05 | View booked appointments | Independent and testable. | Pass |
| US06 | Reschedule an appointment | Requires a previously booked appointment. | Rewrite |
| US07 | Cancel an appointment | Requires an existing appointment. | Rewrite |
| US08 | Receive booking confirmation | Depends on successful booking. | Rewrite |
| US09 | Receive appointment reminders | Requires appointment details and reminder scheduling. | Rewrite |
| US10 | Receive cancellation notification | Depends on appointment cancellation. | Rewrite |
| US11 | Set doctor working hours | Independent and testable. | Pass |
| US12 | Block unavailable time slots | Independent and testable. | Pass |
| US13 | View daily appointment schedule | Independent and testable. | Pass |

## 3.3 Rewritten User Stories

The following stories have been refined to make their expected behaviour more specific and testable.

**US06 – Rescheduling**

As a patient with a confirmed appointment, I want to select another available appointment slot so that I can change my consultation time.

**US07 – Cancellation**

As a patient with a confirmed appointment, I want to cancel my appointment so that the reserved slot becomes available to other patients.

**US08 – Booking Confirmation**

As a patient who has successfully booked an appointment, I want to receive a confirmation notification containing the doctor name, date and time so that I can verify my booking.

**US09 – Appointment Reminder**

As a patient with a confirmed appointment, I want to receive a reminder 24 hours before my appointment so that I can prepare for my consultation.

**US10 – Cancellation Notification**

As a patient who has cancelled an appointment, I want to receive a cancellation confirmation so that I know the appointment is no longer active.

## 3.4 INVEST Validation After Rewriting

| Story ID | Independent | Negotiable | Valuable | Estimable | Small | Testable |
|---|---|---|---|---|---|---|
| US06 | Yes | Yes | Yes | Yes | Yes | Yes |
| US07 | Yes | Yes | Yes | Yes | Yes | Yes |
| US08 | Yes | Yes | Yes | Yes | Yes | Yes |
| US09 | Yes | Yes | Yes | Yes | Yes | Yes |
| US10 | Yes | Yes | Yes | Yes | Yes | Yes |

## Conclusion

All thirteen user stories were reviewed using the INVEST principles. Five stories were refined to improve clarity, independence and testability. The revised stories are suitable for estimation and sprint planning.