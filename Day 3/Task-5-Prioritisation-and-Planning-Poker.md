# Task 5 – Prioritisation and Planning Poker

## 5.1 Introduction

Prioritisation helps the team identify which user stories should be developed first based on business value and implementation effort.

Planning Poker is an estimation technique used by Agile teams to estimate the relative complexity of user stories.

## 5.2 Prioritised Product Backlog

The user stories are prioritised based on business value and estimated effort.

| Story ID | User Story | Business Value | Effort | Priority |
|---|---|---|---|---|
| US01 | Patient registration and login | High | Medium | High |
| US02 | Search doctors by speciality | High | Low | High |
| US03 | View available appointment slots | High | Medium | High |
| US04 | Book an appointment | Very High | High | Critical |
| US05 | View booked appointments | High | Low | High |
| US06 | Reschedule an appointment | High | Medium | High |
| US07 | Cancel an appointment | High | Low | High |
| US08 | Booking confirmation notification | Medium | Low | Medium |
| US09 | Appointment reminders | High | Medium | High |
| US10 | Cancellation notification | Medium | Low | Medium |
| US11 | Set doctor working hours | High | Medium | High |
| US12 | Block unavailable slots | High | Medium | High |
| US13 | View daily doctor schedule | Medium | Medium | Medium |

## 5.3 Business Value Versus Effort

| Category | Meaning | User Stories |
|---|---|---|
| High Value – Low Effort | Implement early to deliver quick benefits. | US02, US05, US07 |
| High Value – Medium Effort | Important features requiring moderate development. | US01, US03, US06, US09, US11, US12 |
| High Value – High Effort | Important features requiring greater development effort. | US04 |
| Medium Value – Low Effort | Useful features that can be implemented quickly. | US08, US10 |
| Medium Value – Medium Effort | Supporting features for efficient operations. | US13 |

## 5.4 Planning Poker

Planning Poker uses story points to estimate the relative effort, complexity and uncertainty involved in completing a user story.

A Fibonacci-based scale is used:

**1, 2, 3, 5, 8, 13**

### Planning Poker Estimation Round

Assume that the team consists of three developers who independently estimate each story.

| Story ID | Developer 1 | Developer 2 | Developer 3 | Final Story Points |
|---|---:|---:|---:|---:|
| US01 | 3 | 3 | 5 | 3 |
| US02 | 2 | 2 | 3 | 2 |
| US03 | 3 | 5 | 3 | 3 |
| US04 | 8 | 8 | 13 | 8 |
| US05 | 2 | 2 | 3 | 2 |
| US06 | 5 | 5 | 8 | 5 |
| US07 | 3 | 2 | 3 | 3 |
| US08 | 2 | 3 | 2 | 2 |
| US09 | 3 | 5 | 3 | 3 |
| US10 | 2 | 2 | 3 | 2 |
| US11 | 3 | 5 | 3 | 3 |
| US12 | 3 | 3 | 5 | 3 |
| US13 | 3 | 3 | 5 | 3 |

**Note:** These are illustrative planning estimates. In an actual Planning Poker session, developers discuss differences before agreeing on a final estimate.

## 5.5 Difference Between Story Points and Hours

| Story Points | Hours |
|---|---|
| Measure relative effort and complexity. | Measure actual time spent. |
| Consider complexity, uncertainty and effort. | Represent the duration required for a task. |
| Do not have a fixed time equivalent. | Measured in hours. |
| Used for sprint planning and estimating backlog items. | Used for scheduling and tracking work. |
| Estimated collaboratively by the development team. | Often tracked by individual team members. |

**Example:**

A story estimated at 5 story points does not necessarily mean 5 hours of work. It represents a relative level of complexity compared with other stories.

## 5.6 Sprint Planning Considerations

The team should select high-priority stories based on:

- Business value.
- Story-point estimates.
- Team capacity.
- Dependencies between stories.
- Definition of Ready.

The team should avoid committing to more work than its available sprint capacity.

## Conclusion

The product backlog has been prioritised based on business value and effort. Planning Poker has been used to estimate all thirteen user stories using a Fibonacci-based scale. Story points help the team understand relative complexity, while hours measure actual time.