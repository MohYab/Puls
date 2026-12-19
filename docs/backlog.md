# Backlog – Puls

**Status:** all 20 user stories are done. The MVP was frozen after week 46 (November 2026).

Priority: P1 = must have, P2 = should have, P3 = out of scope (future).

## User stories

| ID    | As a...      | I want to...                                                               | So that...                                    | Prio | Status          |
| ----- | ------------ | -------------------------------------------------------------------------- | --------------------------------------------- | ---- | --------------- |
| US-01 | Doctor/Admin | log in                                                                     | I can access my workspace                     | P1   | Done (week 5–6) |
| US-02 | Doctor       | see today's appointments                                                   | I understand my schedule quickly              | P1   | Done (week 7)   |
| US-03 | Doctor       | see my next appointment                                                    | I know what is coming next                    | P1   | Done (week 7)   |
| US-04 | Doctor       | see my calendar                                                            | I can plan my working day                     | P1   | Done (week 8) ¹ |
| US-05 | Doctor       | create an appointment                                                      | I can book a patient                          | P1   | Done (week 8) ² |
| US-06 | Doctor       | edit an appointment                                                        | I can correct scheduling changes              | P1   | Done (week 8)   |
| US-07 | Doctor       | cancel an appointment                                                      | unavailable times are freed                   | P1   | Done (week 8)   |
| US-08 | Doctor       | create documentation after an appointment                                  | the visit is documented                       | P1   | Done (week 10)  |
| US-09 | Doctor       | edit documentation                                                         | I can correct mistakes                        | P1   | Done (week 10)  |
| US-10 | Doctor       | view a patient's appointment history                                       | I understand previous visits                  | P1   | Done (week 9)   |
| US-11 | Doctor       | search for a patient                                                       | I can find the correct patient                | P2   | Done (week 9)   |
| US-12 | Doctor       | use a documentation template                                               | repetitive documentation is easier            | P2   | Done (week 11)  |
| US-13 | Doctor       | see previous documentation                                                 | I have context for future visits              | P2   | Done (week 10)  |
| US-14 | Admin        | see appointments across doctors                                            | I can manage the schedule                     | P2   | Done (week 12)  |
| US-15 | Admin        | manage appointment types                                                   | the organization has fixed categories         | P2   | Done (week 12)  |
| US-16 | Doctor       | share a note with another doctor                                           | a colleague has context for a visit           | P2   | Done (week 12)  |
| US-17 | Doctor/Admin | change the status of an appointment                                        | the schedule shows what happened              | P2   | Done (v.43)     |
| US-18 | Doctor/Admin | register and edit patients                                                 | new patients can be booked                    | P1   | Done (v.43)     |
| US-19 | Admin        | manage doctors and patients (add doctors, deactivate patients and doctors) | staff can use the system and records are kept | P2   | Done (v.43)     |
| US-20 | Doctor/Admin | change my details and password                                             | my account stays correct and secure           | P1   | Done (v.43)     |

The former US-19 and US-20 (add doctors) were combined during the final clean-up, since both cover admin management of staff and patients and were built together in v.43.

¹ Day view in week 8; the week view was added in v.44 (decisions #41).
² An unknown patient, doctor or type in the request gives 400 (decisions #42).

## Moved out of the MVP during the project

| Item                                   | Why                                            | Decision |
| -------------------------------------- | ---------------------------------------------- | -------- |
| Warning for unsaved changes            | `useBlocker` requires a data router            | #27      |
| Patient login and patient consent      | Needs strong identification and access logging | #18, #38 |
| Admin user management (`/admin/users`) | COULD, not needed for the demo                 | –        |
| Deleting patients or doctors           | Records must be kept; deactivated instead      | #51      |
| More than one role per user            | Not needed for the MVP                         | #53      |
| More than one clinic per installation  | Multi-tenancy affects every query              | –        |

## Future development

AI-assisted documentation, speech-to-text, video appointments, SMS/email
integration, external healthcare system integrations, advanced permissions,
patient portal with patient-controlled sharing and consent, access logging
(Patient Data Act), warning for unsaved changes, mobile app, advanced
analytics. See the [future roadmap](future-roadmap.md).
