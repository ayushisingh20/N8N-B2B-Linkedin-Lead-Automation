# Lead Finder and Connection Note Writer

An n8n workflow that finds leads by job title and location, drafts a personalised LinkedIn connection note for each, and saves everything to Google Sheets. Notes are sent manually.

## Demo
https://github.com/user-attachments/assets/3bfe41c8-9a2e-46f8-9f1a-6e118496365f

## Workflow Screenshot
<img width="1440" height="900" alt="Screenshot 2026-12-27 at 4 52 23 PM" src="https://github.com/user-attachments/assets/fdc5480b-9d8c-4428-9550-b3c809a4e200" />

## Step by step
1. **On form submission:** collects job title, location and number of leads.
2. **Read Existing Leads:** reads people already saved in the sheet.
3. **Build Search:** creates the search URL and lists recent search results to exclude.
4. **Run an Actor:** runs the lead search on Apify (`b2bsearch/apollo-url-leads-scraper`).
5. **Get dataset items:** fetches the search results.
6. **Keep New Leads:** removes blanks and people already in the sheet.
7. **Loop Over Items:** handles one lead at a time.
8. **Get Recent Posts / Get Post Items:** fetches the lead's latest public post from the past month (`harvestapi/linkedin-profile-posts`).
9. **Personalize Outreach:** Google Gemini writes a short connection note.
10. **Add to Google Sheet:** saves the lead and note, then the loop moves to the next person.

## Tools
n8n, Apify, Google Gemini, Google Sheets

## Setup
1. Install the Apify node in n8n and import `workflow.json`.
2. Create a Google Sheet with a tab named `Leads v2` and these headers:
   `fullName, linkedinUrl, connectionMessage, firstName, jobTitle, headline, email, emailType, phone, companyName, companyDomain, companyIndustry, companySize, location, topSkills, languages, companyDescription, recentPost, personId, searchDatasetId, searchedAt`
3. Replace `YOUR_GOOGLE_SHEET_ID` by selecting your sheet in both Google Sheets nodes.
4. Connect Apify, Gemini and Google Sheets credentials.
5. Test with 3 leads.

## Limitations
- Apify Actors have usage costs and free plan limits.
- A search can return people you already have, which are then skipped.
- Data may be incomplete or out of date. Check each note before sending.
- Scraping LinkedIn data is against LinkedIn's terms. Use at your own risk and follow data protection laws.
