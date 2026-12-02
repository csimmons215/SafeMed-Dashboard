# Student prompt — SafeMed Dashboard

Paste everything under the line into an AI session that has this repo open. The app already signs in and shows the Patient. This prompt adds patient-specific observations, allergy alerts, prescriptions across statuses with dosage, and a medication safety reminder.

Students must sign out and sign in again after the scope change, or the new read is rejected.

---

I want my app to get observations and clean up the UI to follow industry standards.

Context you must keep:

- Patient-facing SMART on FHIR app. Static files only. GitHub Pages. No React, no build step, no backend, no new folder.
- Files: `launch.html` starts sign-in. `index.html` is the page after sign-in. Library already loaded: `https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`.
- Sign-in already works. `FHIR.oauth2.authorize` in `launch.html`, `FHIR.oauth2.ready` then `client.patient.read()` in `index.html`. Keep that flow.
- Current scope in `launch.html` includes `launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/AllergyIntolerance.read patient/MedicationRequest.read`. Add `patient/Condition.read` and `patient/Immunization.read` to that same string. Do not remove the existing scopes.
- FHIR R4. Reads only. Do not create or update resources.
- FHIR R4 reads only. Do not create or update FHIR resources. The app may upload an encrypted IPS file to the course SMART Health Link demo service after the patient chooses to share it.
- Read only these patient resources: Patient, Observation, AllergyIntolerance, MedicationRequest, Condition, and Immunization. Do not fetch other resource types.

Observations to show, for the signed-in patient only:

- Height, LOINC `8302-2`
- Blood pressure. Prefer panel `85354-9` and read systolic `8480-6` and diastolic `8462-4` from `component`. If the server returns separate observations, use those codes.
- HDL, LOINC `2085-9`
- LDL, LOINC `13457-7`

Search observations with the patient id from the authorized client, not a hardcoded id. Request the codes above. If several results exist for one code, show the most recent by `effectiveDateTime` or `issued`. Read `valueQuantity` (value and unit). If a value is missing, show "Not recorded" for that row. If the search returns nothing, show an empty state that says the sandbox patient has no matching observations. A failed search shows a plain-language error and still shows the patient identity.

Week 10 IPS and SMART Health Link sharing:

- Add sharing to the existing SafeMed dashboard; do not replace its identity, results, allergy, prescription, or sign-out UI, and do not copy the demo app wholesale.
- For the signed-in patient, use the authorized client to read Condition and Immunization in addition to the existing Patient, Observation, AllergyIntolerance, and MedicationRequest data.
- Assemble an IPS-style FHIR R4 document Bundle with a Composition and sections for problems, allergies, medications, immunizations, and results. Show the patient what categories and counts will be shared before creating a link.
- Only after the patient selects "Create health link", encrypt the Bundle with the SMART Health Links JWE format and upload the ciphertext to the course demo host. Generate a SMART Health Link and a QR code that a compatible viewer can scan.
- Label this as a course demonstration and use sandbox patient data only. Do not commit a plaintext or encrypted patient summary file into the repository. Explain that anyone with the link or QR may be able to access the shared summary.
- If a read fails, keep the dashboard and patient identity visible and tell the user which parts of the summary may be missing.

Allergy and medication tracker:

- Search `AllergyIntolerance` for the authorized patient only. Show recorded allergy substances, clinical status, and reaction details including severity when present. Do not imply that an empty allergy search confirms there are no allergies.
- Search `MedicationRequest` for the authorized patient only, without filtering to active status. Show medication name, recorded status, and dosage directions (text, dose quantity, route, or timing when available). Group records into Active prescriptions, On hold, Past prescriptions (Cancelled, Completed, or Stopped), and Other statuses (such as Draft or Unknown). Make every group collapsible and closed by default to save space, with an item count in each group heading. Give every medication a readable status label and distinct status color; text must remain present so color is not the only cue. If dosage is absent, say it is not recorded and advise checking with a doctor or pharmacist.
- Show a medication safety reminder: take medicines as prescribed, check with a doctor or pharmacist before changing a dose or starting a medicine, and seek emergency help for a suspected severe allergic reaction. Make clear the app does not check drug interactions or replace professional advice.
- Give each tracker a loading state, useful empty state, and plain-language error. A failure in one tracker must not hide patient identity or the other sections.

UI, on `index.html` only:

- One page titled as the patient's record. Identity first (name, gender, birth date, age), then "Recent results", "Allergy alerts", "Prescriptions", "Medication safety reminder", and "Share your summary" sections.
- Patient-facing labels: Height, Blood pressure, HDL, LDL. Blood pressure displays as systolic/diastolic with the unit.
- Show the number and the unit together. Show the date of the result when the resource has one.
- Keep name formatting defensive: FHIR `name` is a list; do not assume `name[0].given` exists.
- Loading state while data is in flight. Errors are text, not a blank page.
- Semantic HTML, visible labels, text and numbers not conveyed by color alone, readable body text, usable on a phone width. Static CSS in the page. No component library and no external stylesheet.
- Leave the sign-in and health-check links for the signed-out view. Leave sign-out working. After adding scopes, tell the student to sign out and sign in again.
- Comment each new function in plain language: what it requests, which field it reads, and what the student should see.

Also return:

- The files you changed
- The new scope string
- A short test list: sign in again to grant new scopes; confirm identity, results, allergies, and prescriptions; create a link with a sandbox patient; scan it with a compatible viewer; confirm summary sections or empty states; confirm a failed read leaves the dashboard usable.
