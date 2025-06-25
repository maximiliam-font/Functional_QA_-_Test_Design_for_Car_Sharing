## Functional QA & Test Design for Urban Routes Car Sharing
>"To understand is to honor the truth beneath the surface"
<br/>

In this project, I developed a comprehensive process for analysis, test design, and technical documentation to validate the “Car Sharing” functionality within the Urban Routes application, focusing on two environments:
-	Google Chrome, resolution 800x600
-	Firefox, resolution 1920x1080
<br/>
The main goal was to ensure a consistent, secure, and functional user experience, applying QA techniques such as equivalence partitioning, boundary value analysis, positive and negative testing, and scenario-based design, while documenting every step clearly and professionally.

## 🎯Project Objective
Ensure that the Car Sharing functionality meets business and design requirements, allowing the user to:
- Select routes and travel modes (“Optimal”, “Flash”, or “Personal”).
- Choose the appropriate tariff and add driver’s license information and payment method.
- Correctly interact with the map, tariff panels, and additional order requirements.
- Complete the car reservation flow reliably, considering both interface and logic constraints.

## Features Analyzed and Validated
-	🚗 Full Car Sharing service flow.
-	💳 Validation of Payment Method and Add Card windows.
-	🕒 License verification timer observation.
-	⚠️ Handling of errors in required fields and input restrictions.
-	🔁 Post-critical action behavior: reserve, cancel, or modify a trip.

## 🛠️ Applied Technical Skills
#### Requirements Analysis
-	Reviewed and analyzed functional requirements and Figma designs.
-	Identified dependencies between fields, panels, and flows.
-	Translated complex requirements into checklists and executable test cases.
-	Critical analysis of edge cases, gray areas, and system constraints.
-	Prepared base documentation for full and traceable test coverage.
  
 --- 

#### QA Foundations
-	Applied equivalence partitioning and boundary value analysis to fields like Card Number, Security Code, Driver’s License.
-	Designed positive and negative tests for both business logic and UI.
-	Tested reservation, cancellation, and alternate flows, ensuring robustness.
<br/>
These techniques were essential to detect inconsistencies in the Payment Method and Driver’s License fields, the areas with the most reported errors.

---

#### Documentation
Generated organized documentation suitable for real QA usage:
-	 Reservation Form Design Checklist: spelling, layout, central map, pop-up windows (“Car Reserved”, “Are you sure you want to cancel the trip?”, “Trip Cancelled”).
-	Payment Method / Add Card Functionality Checklist: coverage of mandatory fields, format restrictions, and boundary testing.
-	 Reserve Button Test Cases: positive and negative scenarios, field completion, and address status.
-	Car Reservation Test Cases: map interaction, tariff selection, and field error handling.
<br/>
Each document ensures clarity, traceability, and easy maintenance, including columns for Jira bug report links.

---

#### Tools
-	`Google Sheets ` — documentation of checklists, tables, test cases, and results.
-	`Figma ` — design analysis and visual validation.
-	`Jira ` — bug reporting and tracking.
-	`QA Techniques ` — equivalence partitioning, boundary value analysis, positive/negative testing, scenario-based design.
-	`Test Environments ` — cross-browser testing on Chrome 800x600 and Firefox 1920x1080.

## ⚙️ Functionalities Analyzed and Validated
#### Reservation Form Design
- Visual validation of elements, layout, spelling, and pop-ups.
- Evaluation of the vehicle map, tariff panel, and car selection.
- Verification of Figma design consistency.

---

#### Payment Method and Add Card Windows
- Format validation for Card Number, Security Code, and input restrictions.
- Tests for adding multiple cards and button functionality.
- Detected validation errors: system currently accepts invalid input, e.g., letters in numeric fields.

---

#### Reserve Button
- Coverage of all key requirement scenarios.
- Positive and negative tests considering completed, empty, or cancelled fields.
- Observation of the free waiting time timer (not currently implemented).

---

#### Overall Reservation Functionality
- Full car reservation flow validation based on selected tariff and map availability.
- Tested critical interactions: vehicle selection, panel updates, handling required field errors.
- Generated detailed bug reports in Jira with clear descriptions of what, how, and when the issue occurs.

## 📦 Demonstrated Skills
-	Critical and structured requirements analysis.
-	Checklist and technical test case design.
-	Professional and traceable documentation.
-	Coverage using EP, BVA, and positive/negative testing.
-	Observation and analytical thinking in UI and logic.
-	Identification of risks and critical dependencies.
-	Effective communication of test results and issues.

## 🧩 Key Takeaways
-	Detected inconsistencies in Payment Method and Driver’s License fields allowing invalid data.
-	Anticipated scenarios where the Reserve button remains inactive if addresses are missing.
-	Documented positive and negative flows for reproducibility.
-	Generated clear, structured Jira bug reports.
-	Validated design adaptability and consistency across browsers and resolutions.

## Conclusion
This project allowed me to demonstrate my ability as a QA Engineer Junior in a product-like environment:
-	Covered analysis, test design, documentation, and validation of key functionalities.
-	Detected critical areas needing validation improvement, such as payment fields and license input.
-	Incorporated developer feedback to enhance quality and learning.
-	Deliverables show discipline, critical thinking, and mastery of QA best practices, proving readiness to contribute quality from day one.

##
Thank you for reviewing my work.
For further information, collaboration opportunities, or access to additional materials, please use the contact channels below:

Professional Contacts
<div align="left">
  <a href=https://www.linkedin.com/in/maximiliano-fuentes-morales-qa/><img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/linkedin/default.svg" width="32" height="20" alt="linkedin logo"  /></a>
  <a href=https://discordapp.com/users/maximilian_21./><img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/discord/default.svg" width="32" height="20" alt="discord logo"  /></a>
  <a href=maximiliano.fuentes.mor@gmail.com><img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/gmail/default.svg" width="32" height="20" alt="gmail logo"  />
</div>
    
---

#### Project Materials
<a href="https://docs.google.com/document/d/1E8ZYnQT4qKxlXy2hFWqxdiIpHamoyJM7/edit?usp=sharing&ouid=117329030757686447056&rtpof=true&sd=true">Functional QA & Test Design(Spanish)</a>
