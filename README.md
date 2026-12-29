# MediConnect – Hospital Appointment Automation System

An automated hospital appointment booking system built using **n8n, Python, Google Sheets, HTML, CSS, JavaScript, and Gmail integration**.

MediConnect simplifies the appointment booking process by automating patient registration, doctor availability validation, appointment slot allocation, record management, and email confirmations.

---

## 1. Project Overview

MediConnect is a web-based hospital appointment automation system designed to reduce manual work involved in managing patient appointments.

Patients can submit their appointment requests through a web interface by providing their personal details, selecting a medical specialty, choosing a preferred date, and selecting a preferred time.

The submitted information is sent to an n8n workflow through a Webhook. The workflow processes the request, checks doctor availability, identifies existing patients, allocates an available appointment slot, and stores the appointment details in Google Sheets.

Once the appointment is successfully registered, an automated confirmation email is sent to the patient's email address.

## 2. Key Features

- **Online Appointment Booking:** Patients can submit appointment requests through a web interface.
- **Patient Registration:** Automatically registers new patients.
- **Existing Patient Identification:** Identifies returning patients using their registered phone number.
- **Doctor Availability Validation:** Checks doctor schedules and availability before confirming appointments.
- **Automated Slot Allocation:** Selects an available appointment slot based on the requested date and preferred time.
- **Unique Appointment ID Generation:** Generates unique appointment IDs for every successful booking.
- **Google Sheets Integration:** Stores and manages patient and appointment records.
- **Email Confirmation:** Automatically sends appointment confirmation emails through Gmail.
- **Workflow Automation:** Handles the complete booking process using n8n.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Webpage structure |
| CSS | User interface and styling |
| JavaScript | Form validation and Webhook integration |
| n8n | Workflow automation and orchestration |
| Python | Backend validation and appointment processing |
| Google Sheets | Patient, doctor, schedule, and appointment data management |
| Gmail | Automated appointment confirmation emails |
| Webhooks | Communication between the webpage and n8n |

## 4. System Architecture

The application follows a frontend-to-automation architecture.

```text
             PATIENT
                |
                v
       MediConnect Website
          (HTML/CSS/JS)
                |
                v
          n8n Webhook
                |
                v
       Request Validation
                |
                v
       Fetch Hospital Data
                |
                v
       Doctor Availability
             Check
                |
                v
       Appointment Slot
            Selection
                |
                v
       Patient Identification
                |
          +-----+-----+
          |           |
          v           v
      New Patient  Existing Patient
          |           |
          v           |
    Register Patient  |
          |           |
          +-----+-----+
                |
                v
       Generate Appointment ID
                |
                v
       Register Appointment
          in Google Sheets
                |
                v
          Merge Data
                |
                v
       Gmail Confirmation
                |
                v
        Patient Receives
         Confirmation Email
```

## 5. End-to-End Workflow Explanation

### Step 1: Patient Submits an Appointment Request

The patient accesses the MediConnect website and enters:

- Full Name
- Phone Number
- Email Address
- Medical Specialty
- Preferred Appointment Date
- Preferred Time

The webpage performs basic input validation and submits the request to the n8n Webhook.

### Step 2: Webhook Receives the Request

The n8n Webhook receives the appointment details using an HTTP POST request.

The incoming request is processed and passed through the workflow for further validation.

### Step 3: Fetch Hospital Data

The workflow retrieves the required information from Google Sheets.

The hospital database contains four sheets:

- **Doctors:** Doctor IDs, names, departments, consultation fees, and status.
- **Schedules:** Doctor availability, working days, start times, and end times.
- **Patients:** Patient IDs, names, phone numbers, and registration details.
- **Appointments:** Appointment IDs, patient IDs, doctor IDs, dates, time slots, and booking status.

The retrieved information is combined for appointment processing.

### Step 4: Validate Doctor Availability

Python logic validates the appointment request against the available doctor schedules.

The workflow checks:

- Whether the requested specialty has an active doctor.
- Whether the doctor works on the requested day.
- Whether the requested date and preferred time are valid.
- Whether the requested appointment slot is already occupied.

If the requested conditions cannot be satisfied, the workflow returns an appropriate response.

### Step 5: Select an Available Appointment Slot

After successful validation, the workflow identifies an available time slot based on the doctor's schedule and the patient's preferred time.

The selected appointment details are passed to the next stage.

### Step 6: Identify New and Existing Patients

The workflow checks the patient's phone number against existing patient records.

**For new patients:**
- Generates a new patient ID.
- Creates a patient record.
- Registers the patient in Google Sheets.

**For existing patients:**
- Identifies the existing patient record.
- Reuses the existing patient ID.
- Avoids creating duplicate patient records.

### Step 7: Generate a Unique Appointment ID

Python logic generates a unique appointment ID by checking previously registered appointment IDs.

Example:

- MC1001
- MC1002
- MC1003
- MC1004

Each successful appointment receives a unique identifier.

### Step 8: Register the Appointment

The workflow prepares the appointment record and stores it in the Appointments sheet in Google Sheets.

The appointment includes:

- Appointment ID
- Patient ID
- Doctor ID
- Appointment Date
- Start Time
- End Time
- Reason / Specialty
- Appointment Status
- Creation Timestamp

The appointment status is set to **Confirmed** after successful registration.

### Step 9: Send Email Confirmation

After the appointment is registered, the workflow combines the appointment information with the patient's email address.

The Gmail integration automatically sends a confirmation email containing the appointment ID, doctor information, specialty, appointment date, and time.

The email address is used for notification and is not stored in the Google Sheets database.

### Step 10: Return the Webhook Response

The workflow returns the booking result to the website.

The patient receives a success or failure response based on the appointment processing result.

---

## 6. Project Folder Structure

```text
MediConnect/
│
├── README.md
│
├── index.html
│
├── workflow.json
│
└── workflow-reference.png
```

| File | Description |
|---|---|
| README.md | Project documentation |
| index.html | Complete frontend implementation, including HTML, CSS, and JavaScript |
| workflow.json | Exported n8n workflow configuration |
| workflow-reference.png | Screenshot of the complete n8n workflow |

## 7. Setup and Installation

### Prerequisites

Before running the project, make sure you have:

- An n8n account or self-hosted n8n instance.
- A Google account with Google Sheets access.
- A Gmail account for sending confirmation emails.
- A GitHub account.
- A web browser.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/MediConnect.git
```

Navigate to the project folder:

```bash
cd MediConnect
```

### Step 2: Configure Google Sheets

Create a Google Sheets workbook containing the following sheets:

1. Doctors
2. Schedules
3. Patients
4. Appointments

Add the required column headers and sample hospital data.

### Step 3: Import the n8n Workflow

1. Open your n8n instance.
2. Import the `workflow.json` file.
3. Configure Google Sheets credentials.
4. Configure Gmail credentials.
5. Verify the Google Sheets document and sheet mappings.
6. Activate the workflow when ready.

### Step 4: Configure the Webhook

Copy the appropriate n8n Webhook URL.

Update the Webhook URL in the JavaScript section of `index.html`.

For a published website, use the production Webhook URL after activating the workflow.

### Step 5: Run the Website

Open `index.html` in a browser or host it using a static website hosting service.

Submit a test appointment request and verify the workflow execution in n8n.

---

## 8. Error Handling

The workflow includes validation for common appointment booking conditions, such as:

- Missing required information.
- Invalid appointment requests.
- Inactive doctors.
- Doctors unavailable on the requested day.
- Unavailable appointment slots.
- Failed appointment validation.

Appropriate responses are returned when an appointment cannot be processed successfully.

## 9. Future Enhancements

The following improvements can extend the functionality of MediConnect:

- Google Calendar integration for appointment scheduling.
- Appointment cancellation and rescheduling.
- Automated appointment reminders.
- Doctor and hospital administration dashboard.
- Patient appointment history.
- Enhanced authentication and access control.
- Improved duplicate booking prevention.
- Advanced reporting and analytics.

## 10. Learning Outcomes

Through this project, I gained practical experience in:

- Building end-to-end automation workflows using n8n.
- Writing Python logic for data validation and processing.
- Integrating frontend applications with backend automation through Webhooks.
- Working with Google Sheets as a structured data source.
- Implementing conditional workflow logic and data merging.
- Automating email notifications using Gmail integration.
- Designing and testing multi-step business automation processes.

## 11. Author

**Developed by:** Vishnu Vardhan Gadiraju

**Project:** MediConnect – Hospital Appointment Automation System

**GitHub:** https://github.com/YOUR_USERNAME

---

*This project was developed as a practical automation prototype to demonstrate how workflow automation can simplify hospital appointment management.*
