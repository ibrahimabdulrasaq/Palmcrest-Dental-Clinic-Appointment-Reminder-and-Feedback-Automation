# Palmcrest Dental Clinic Appointment Reminder and Feedback Automation

## Project Overview

The Palmcrest Dental Clinic Appointment Reminder and Feedback Automation is an n8n automation project designed around a dental clinic business scenario.

The project consists of three connected workflows that handle appointment reminders, post-appointment feedback requests and patient feedback collection.

Using n8n, Google Sheets, Gmail, Tally and Telegram, I built a system that automates communication with patients and helps the clinic keep track of feedback submissions.

<img width="1366" height="572" alt="Workflow Screenshot" src="https://github.com/user-attachments/assets/adc37cee-3152-47cf-8097-86d28f879453" />

<img width="688" height="478" alt="Appointment Workflow Run Case" src="https://github.com/user-attachments/assets/6c7c1e48-e8d6-47c8-85d9-76c610d7e6d1" />

<img width="680" height="467" alt="Feedback Request Workflow Run Case" src="https://github.com/user-attachments/assets/4ac26e32-a446-4593-8139-a1396b69ea95" />

<img width="663" height="465" alt="Feedback Collection Workflow Run Case" src="https://github.com/user-attachments/assets/0635164b-69dd-449a-bea1-13bced432d26" />

## Project Objectives

- Automate appointment reminder emails for patients with upcoming appointments.
- Send feedback request emails after completed appointments.
- Collect patient feedback through an online form.
- Store submitted feedback in Google Sheets.
- Notify the clinic when new patient feedback is received through Telegram.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Sheets | Store appointment records and patient feedback |
| Gmail | Send appointment reminders and feedback request emails |
| Tally | Collect patient feedback through an online form |
| Telegram | Notify the clinic when new feedback is submitted |
| JavaScript | Clean and structure incoming feedback data |
| Mermaid | Visualise workflow architecture |

---

## Workflow 1: Appointment Reminder Automation

### Overview

This workflow automatically checks appointment records and sends reminder emails to patients whose appointments are scheduled for the following day.

### Workflow Process

1. **Schedule Trigger:** Initiates the workflow daily.
2. **Retrieve Appointment Records:** Retrieves appointment records from Google Sheets.
3. **Appointment Date Check:** Checks whether the appointment date is tomorrow.
4. **Status and Reminder Check:** Checks whether the appointment status is either `Booked` or `Confirmed` and whether the `reminder_sent` field is empty.
5. **Send Reminder Email:** Sends an appointment reminder to the patient through Gmail.
6. **Update Google Sheets:** Updates the `reminder_sent` field to `Yes` after the reminder email is sent.

### Workflow Process Mapping
<img width="1032" height="2802" alt="image" src="https://github.com/user-attachments/assets/24915773-a476-46f1-acd4-40569d8cfa32" />

### Implemented Workflow Diagram (What I implemented in n8n)

```mermaid
flowchart TD
    A([Schedule Trigger<br/>Daily execution])
    B[Google Sheets<br/>Retrieve appointment records]
    C{Is appointment date<br/>tomorrow?}
    D{Status is Booked or Confirmed<br/>AND reminder_sent is empty?}
    E[Gmail<br/>Send appointment reminder email]
    F[Google Sheets<br/>Update reminder_sent to Yes]
    G([Workflow Complete])

    A --> B
    B --> C
    C -- Yes --> D
    C -- No --> G
    D -- Yes --> E
    D -- No --> G
    E --> F
    F --> G

    style A fill:#DCEEFF,stroke:#2471A3,color:#17324D
    style B fill:#DDF4E4,stroke:#27834A,color:#173D25
    style C fill:#FFF0D9,stroke:#D99A32,color:#49320B
    style D fill:#FFF0D9,stroke:#D99A32,color:#49320B
    style E fill:#FCE4E4,stroke:#C94C4C,color:#542020
    style F fill:#DDF4E4,stroke:#27834A,color:#173D25
    style G fill:#DCEEFF,stroke:#2471A3,color:#17324D
```

---

## Workflow 2: Patient Feedback Follow-up Automation

### Overview

This workflow checks completed appointments from the previous day and sends patients an email requesting feedback about their visit.

The feedback request email contains a link to a Tally feedback form.

### Workflow Process

1. **Schedule Trigger:** Initiates the workflow daily.
2. **Retrieve Appointment Records:** Retrieves appointment records from Google Sheets.
3. **Appointment Date Check:** Checks whether the appointment date was yesterday.
4. **Status and Feedback Check:** Checks whether the appointment status is `Completed` and the `feedback_sent` field is empty.
5. **Send Feedback Request Email:** Sends the patient an email containing a link to the Tally feedback form.
6. **Update Google Sheets:** Updates the `feedback_sent` field to `Yes` after the feedback request email is sent.

### Workflow Process Mapping
<img width="1030" height="3028" alt="image" src="https://github.com/user-attachments/assets/af4f5a40-2024-47e2-bca6-c667dbc1c945" />

### Implemented Workflow Diagram (What I implemented in n8n)

```mermaid
flowchart TD
    A([Schedule Trigger<br/>Daily execution])
    B[Google Sheets<br/>Retrieve appointment records]
    C{Was appointment date<br/>yesterday?}
    D{Status is Completed<br/>AND feedback_sent is empty?}
    E[Gmail<br/>Send feedback request email]
    F[Google Sheets<br/>Update feedback_sent to Yes]
    G([Workflow Complete])

    A --> B
    B --> C
    C -- Yes --> D
    C -- No --> G
    D -- Yes --> E
    D -- No --> G
    E --> F
    F --> G

    style A fill:#DCEEFF,stroke:#2471A3,color:#17324D
    style B fill:#DDF4E4,stroke:#27834A,color:#173D25
    style C fill:#FFF0D9,stroke:#D99A32,color:#49320B
    style D fill:#FFF0D9,stroke:#D99A32,color:#49320B
    style E fill:#FCE4E4,stroke:#C94C4C,color:#542020
    style F fill:#DDF4E4,stroke:#27834A,color:#173D25
    style G fill:#DCEEFF,stroke:#2471A3,color:#17324D
```

---

## Workflow 3: Patient Feedback Collection

### Overview

This workflow captures feedback submitted by patients through the Tally form and processes the submission before storing it in Google Sheets.

It also sends a Telegram notification to the clinic whenever feedback is submitted.

### Feedback Form

The patient feedback form was created using Tally.

The form contains the following fields:

| Field | Description |
|---|---|
| Booking ID | Hidden field used to identify the related appointment |
| Rating | Patient rating from 1 to 5 |
| Comment | Patient's written feedback |

The booking ID is passed to the form through the URL query parameter so that the feedback submission can be associated with the relevant appointment.

### Workflow Process

1. **Tally Trigger:** Detects when a patient submits the feedback form.
2. **Code in JavaScript:** Extracts, cleans and structures the incoming submission data.
3. **Google Sheets:** Appends the cleaned feedback record to the `Feedback Responses` sheet.
4. **Telegram:** Sends a notification containing the submitted feedback details to the clinic.

### Workflow Diagram

```mermaid
flowchart TD
    A([Tally Trigger<br/>Patient submits feedback])
    B[Code in JavaScript<br/>Clean and structure submission data]
    C[(Google Sheets<br/>Append feedback response)]
    D[Telegram<br/>Send feedback notification to clinic]
    E([Workflow Complete])

    A --> B
    B --> C
    C --> D
    D --> E

    style A fill:#DCEEFF,stroke:#2471A3,color:#17324D
    style B fill:#FFF0D9,stroke:#D99A32,color:#49320B
    style C fill:#DDF4E4,stroke:#27834A,color:#173D25
    style D fill:#E5E5FF,stroke:#6257B5,color:#28245C
    style E fill:#DCEEFF,stroke:#2471A3,color:#17324D
```

---

## Google Sheets Structure

The project uses a Google Sheets workbook with two sheets.

### 1. Appointments

This sheet stores the appointment records used by the reminder and feedback follow-up workflows.

The fields include:

- `booking_id`
- `patient_name`
- `email`
- `phone`
- `treatment`
- `dentist`
- `appointment_date`
- `appointment_time`
- `status`
- `reminder_sent`
- `feedback_sent`

### Test Data Sample

<img width="1366" height="630" alt="Appointment Test Data sheet" src="https://github.com/user-attachments/assets/36bcb5e8-40eb-459c-a3eb-366a8af68255" />


### 2. Feedback Responses

This sheet stores feedback submitted through the Tally form.

The fields include:

- `booking_id`
- `rating`
- `comment`
- `submitted_at`

### Sample Response

<img width="1366" height="636" alt="Feebback Response Sheet" src="https://github.com/user-attachments/assets/ce24d367-fbdc-4b8f-abc1-a393c5207f78" />

---

## Overall Project Architecture

<img width="1366" height="572" alt="Workflow Screenshot" src="https://github.com/user-attachments/assets/92a9d458-1cac-42d4-84ed-fe6f4d76c99d" />

The project consists of three workflows working together:

```mermaid
flowchart TD
    A[Appointments Sheet]

    A --> B[Appointment Reminder Workflow]
    A --> C[Feedback Follow-up Workflow]

    B --> D[Gmail Reminder Email]
    C --> E[Gmail Feedback Request Email]

    E --> F[Tally Feedback Form]
    F --> G[Feedback Collection Workflow]

    G --> H[Clean Submission Data]
    H --> I[Feedback Responses Sheet]
    I --> J[Telegram Notification]

    style A fill:#DDF4E4,stroke:#27834A,color:#173D25
    style F fill:#DCEEFF,stroke:#2471A3,color:#17324D
    style I fill:#DDF4E4,stroke:#27834A,color:#173D25
    style J fill:#E5E5FF,stroke:#6257B5,color:#28245C
```

---

## Key Features

- Scheduled appointment reminder automation.
- Appointment status and date-based filtering.
- Automated feedback request emails.
- Tally form integration for patient feedback collection.
- JavaScript-based feedback data cleaning and structuring.
- Automatic feedback record storage in Google Sheets.
- Telegram notifications for new feedback submissions.
- Tracking fields for reminder and feedback request emails.

## Project Learning Outcomes

Working on this project provided practical experience in:

- Building multi-workflow automation systems with n8n.
- Working with Google Sheets as a data source and storage destination.
- Implementing date-based and status-based workflow conditions.
- Integrating external services through their respective n8n nodes.
- Using JavaScript to process incoming form submission data.
- Connecting form submissions to automated data storage and notifications.
- Designing workflows around a business scenario and its automation requirements.

## Conclusion

The Palmcrest Dental Clinic project demonstrates how workflow automation can be applied to appointment communication and patient feedback management.

By combining scheduled workflows with event-driven form processing, the project brings appointment reminders, feedback requests and feedback collection into one connected automation system.

**Project Category:** AI & Business Process Automation  
**Automation Platform:** n8n
