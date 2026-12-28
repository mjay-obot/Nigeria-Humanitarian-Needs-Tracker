# Nigeria-Humanitarian-Needs-Tracker
Tracking the challenges and needs northern Nigerians experience and building a report about it.
##Problem: 
Humanitarian reports in Nigeria are often scattered across Whatsapp messages, PDFs, and spreadsheets. This makes it difficult to see where displacement and humanitarian needs are rising

##Solution: 
Live intake (Google Form) -> AI Classification (Make + OpenAI) -> Database (Google Sheets) -> Dashboard (Looker Studio)

##Data Source: 
IDMC Internal Displacement Updates via HDX, based on aggregated event data from sources including IDMDTM and NEMA. The historical dataset contains no personal data.

##Live links
- Live Dashboard: https://datastudio.google.com/s/l-LyOzyvbhk
- Live Form: https://forms.gle/45heAMT4ovM5SZtN8
- Make link: https://eu1.make.com/public/shared-scenario/DesXKZqSaND/nigeria-humanitarian-automation-project

##Tools:
Google Forms, Make, OpenAI (ChatGPT), Google Sheet, and Looker Studio

##What I built:
- Cleaned and structured historical IDMC displacement data in Google Sheets.
- Built a Looker Studio dashboard showing Total People Affected, Total Reports, People Affected by Location, Reports by Type, Reports by Month, Top urgent cases.
- Created a Google Form for live humanitarian reporting.
- Automated the intake process with Make and used OpenAI to classify report category and urgency.
- Stored classified live reports in Google Sheets for review and follow up.

##Demo Note
PS: The Google Form submission shown in the demo was intentionally exaggerated test data. It was created only to demonstrate the automation workflow and does not represent a real humanitarian incident.
