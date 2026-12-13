# DropLog – SMART on FHIR blood donation app

A static, read-only patient-facing prototype for GitHub Pages, using FHIR R4 and the SMART Health IT sandbox. It displays the signed-in patient's identity, recorded whole-blood, plasma and platelet collection procedures and relevant laboratory observations. It does not determine donation eligibility.

## Files
- `index.html`: responsive donor dashboard, FHIR searches, date/status filters, loading and error states, and SMART Health Link QR sharing.
- `launch.html`: existing SMART standalone OAuth flow with Patient, Observation and Procedure read scopes.
- `health.html`: static hosting check.
- `.nojekyll`: publish static files as-is.
- `prompts/observations-and-ui.md`: historical student prompt for the earlier patient record.
- `launch/launch.html`: legacy patient picker, not linked by the current app and not part of this version.

## Authorization
```text
launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/Procedure.read
```
Sign out and sign in again after changing scopes. The app searches using the authorized patient's ID and does not create or update any FHIR resources.

## FHIR mapping
| Information | Resource | Code |
| --- | --- | --- |
| Identity | Patient | name, gender, birthDate; age calculated |
| ABO and Rh | Observation | LOINC 882-1 |
| ABO group | Observation | LOINC 883-9 |
| Rh type | Observation | LOINC 10331-7 |
| Hemoglobin | Observation | LOINC 718-7 |
| Ferritin | Observation | LOINC 2276-4 |
| HIV antigen/antibody test | Observation | LOINC 56888-1 |
| Whole blood collection | Procedure | SNOMED CT 25179006 |
| Random blood donation | Procedure | SNOMED CT 233555005 |
| Plasmapheresis | Procedure | SNOMED CT 20720000 |
| Plateletpheresis | Procedure | SNOMED CT 72541002 |

The app reads all matching search pages and selects the latest laboratory result by its effective date or issued date. It displays quantity/unit or coded/string answers, and reported interpretation where available. Donation date comes from performedDateTime or performedPeriod; status comes from Procedure.status. The count includes all matching completed procedure records, not a verified lifetime total. Plasmapheresis and plateletpheresis may also be therapeutic procedures; the code alone does not establish donor intent. Separate ABO and Rh results are labeled rather than combined into an inferred blood type. General patient tests are not assumed to be donation-specific. A completed donation does not establish laboratory approval, and a single HIV test is not a complete infection screen. No missing results or donations are fabricated.

## Publish and test
1. GitHub Pages: Settings → Pages → Deploy from a branch → droplog-demo-patient, /(root).
2. Open the published app, sign out, then sign in again.
3. Check identity, blood type, hemoglobin, ferritin and HIV test or explicit missing/empty states.
4. Check donation date/status and completed record count; try date sorting and status filtering if matching records exist.
5. Check a patient without matching records, independent search failures, mobile layout and sign-out.

Sandbox data may not contain the donor codes or tests. A proper donor registry or suitable synthetic FHIR fixtures are required for an end-to-end demonstration of donation-specific results and approval. Booking, notifications, donor eligibility, full infection screening and linking test findings to individual donations are outside this version.

References: [FHIR R4 Observation](https://hl7.org/fhir/R4/observation.html), [FHIR R4 Procedure](https://hl7.org/fhir/R4/procedure.html), [LOINC](https://loinc.org/), [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html).

## Demo patient (demo branch only)

Open the site with `?demo=1`, or select **Try demo patient** from the signed-out screen. This explicitly marked mode reads `demo-patient.json`, a local FHIR R4 collection Bundle containing one fictional Patient, three completed Procedure records and ten Observation records. There is no SMART login or live FHIR server request in demo mode. No data are uploaded automatically; explicit confirmation and a click on Create health link uploads an encrypted summary to the public SHL demo service. The local adapter uses the same patient ID and coded searches as the regular display logic. Exit demo returns to the ordinary app; it does not clear an existing SMART session.

The three fictional completed donations are:

| Date | Type | SNOMED CT |
| --- | --- | --- |
| 2026-05-03 | Whole blood collection | 25179006 |
| 2026-09-14 | Plasmapheresis | 20720000 |
| 2026-12-01 | Plateletpheresis | 72541002 |

 Hemoglobin, ferritin and HIV test observations have a partOf reference to the corresponding Procedure. The current dashboard shows the latest results, not a per-donation laboratory report. All dates, identity and values are fictional; the reported interpretations are demonstration data, not clinical advice.

To test: confirm Emma Jensen, three completed donations, latest hemoglobin 13.8 g/dL, ferritin 12 ng/mL and negative HIV test; check all three donation types; change the date sort and status filter; confirm synthetic data, create the health link, scan its QR code and verify the shared document; exit demo and test normal SMART sign-in separately. The demo is not evidence that the remote sandbox contains the same records.

## SMART Health Links / Kill the Clipboard

The app assembles the displayed latest observations, patient information and matching procedures into a donation-specific FHIR R4 document Bundle, encrypts it locally with JOSE A256GCM and uploads the encrypted document to the public `api.vaxx.link` demo service. The QR code encodes the viewer link containing the decryption key. Use synthetic data only. Anyone with the link may decrypt the document; clearing the QR or exiting the demo does not revoke it. This is not a complete IPS or a clinical production service. External upload, scanning, viewer compatibility and full FHIR validation must be tested separately.
