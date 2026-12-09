🩺 **SafeMed Dashboard**

A patient-friendly dashboard bringing recorded allergies, medication and prescription history, and a medication safety reminder together in one place.

🌟 **Highlights**

-	Displays the signed-in patient’s identity and medication history.

-	Shows recorded allergy alerts and prescriptions grouped by status.

-	Includes a medication safety reminder.

-	Creates an encrypted health summary link and QR code using a classroom demo service.

ℹ️ **Overview**

SafeMed Dashboard is a learning project that explores how a patient-facing app can retrieve and present information from a SMART on FHIR sandbox. I created it to make information such as allergies and prescriptions easier for patients to review in one place. Knowing which allergies are recorded and which prescriptions listed as active or past in the record can help them share their history with doctors and pharmacists when discussing care and medication safety. SafeMed brings the available information together so patients can review it more easily. The app is a static website hosted with GitHub Pages and uses the FHIR client library to connect to a SMART on FHIR R4 sandbox.

✍️ **Author**

My name is Clarissia Simmons. I am a Revenue Cycle Business Analyst and a student at Albany State University. My professional experience and studies have led me to explore how health information technology can help patients access and understand their health information. SafeMed is my project exploring that idea with SMART on FHIR.

🚀 **Usage**

1.	Start at the [SafeMed Dashboard](https://csimmons215.github.io/SafeMed-Dashboard/)
2.	Select Sign In. SafeMed opens the SMART Health IT R4 sandbox; no separate launcher is needed.
3.	The app uses a patient-standalone launch. Select a sandbox patient on the sandbox sign-in page. The demonstration sign-in page says any password is accepted.
4.	Review the requested read permissions and select Approve.
5.	The sandbox returns you to SafeMed. A successful launch shows the patient’s identity, Allergy Alerts, prescription groups, Medication Safety Reminder, and Share Your Summary section.

Settings: No values need to be entered manually. launch.html supplies the public client ID (my_web_app), redirect URI (index.html), sandbox issuer, and requested scopes. The client ID is public configuration, not a secret; the app has no client secret.


⬇️ **Installation**

SafeMed is a website; there is no package to install. Open the link above in a web browser and sign in with a SMART sandbox patient.

💭 Feedback and Contributing

For bugs or suggestions, [open an issue in this repository](https://github.com/csimmons215/SafeMed-Dashboard/issues).

⚠️ **Demo Safety**

Use sandbox data only. The health-link feature uploads an encrypted summary to a public classroom demo service. Anyone with the complete link or QR code may be able to open the summary.

SafeMed is a learning prototype. It does not provide diagnoses or check for medication interactions.

📋**Supporting Explanations**

**Requirement 1:** Working App and Purpose
SafeMed is intended for patients reviewing recorded allergy alerts and prescription history. Compared with the starter app, SafeMed adds its dashboard design, allergy and prescription sections, prescription status groups, medication safety reminder, and Create Health Link feature.

**Requirement 2:** FHIR Data Retrieval and Use
The app reads the signed-in patient with client.patient.read() and uses that patient’s ID for patient-specific requests. It reads AllergyIntolerance records to show recorded allergy details and reads MedicationRequest records—using the patient as the subject—to show prescription names, dosage details when recorded, and statuses. Patient-specific Observation, Condition, and Immunization data can also be included in the IPS-style Health Link summary.

**Requirement 3:** SMART Workflow and Settings
launch.html starts the patient-standalone SMART authorization flow with FHIR.oauth2.authorize(). The patient approves the read scopes, and the sandbox redirects to index.html. There, FHIR.oauth2.ready() restores the authorized client and client.patient.read() reads the patient record. SafeMed uses the fhirclient 3.0.1 library. The app reads FHIR data and does not create or update FHIR records.

**Requirement 4:** Accurate Information and Missing Data
SafeMed displays recorded information and its status when available. Missing dosage is labeled Not recorded. If no allergy records are found, the app explains that this does not confirm the patient has no allergies. A failed data request displays an error message rather than an empty result.

**Requirement 5:** Responsible Development and Limitations
SafeMed is a static classroom prototype hosted on GitHub Pages. Use synthetic sandbox data only. The app contains no private client secret and does not provide diagnoses or check for medication interactions. The Health Link feature uploads an encrypted summary to a public classroom demo service; anyone with the complete link or QR code may be able to open the summary.

**Requirement 6:** “Kill the Clipboard” Feature
SafeMed demonstrates sharing an IPS-style FHIR R4 patient summary through a SMART Health Link and QR code. When the patient selects Create Health Link, the app assembles available records into a summary, encrypts it in the browser, and uploads the encrypted file to the classroom demo service. A compatible viewer can use the link or QR code to access the summary.
