# Hand's and Feet of Christ Hope Ministry: website prototype

Interactive prototype of the ministry's outreach, donation and transparency website.
All shelters, figures, stories and donors are fictional demonstration content, and no real payments are processed.

## Pages

| File | Who it's for |
|---|---|
| `index.html` | Public website: home, about, shelters, campaigns, donating, transparency, impact, volunteering, contact and sign-in |
| `donor.html` | Donor dashboard: donation history, receipts, impact and account settings |
| `admin.html` | Admin dashboard: shelters, campaigns, donations, expenses, reports, volunteers and site content |

Keep the three files in the same folder. They link to each other and share their sample data
through the browser's localStorage, so a change made in `admin.html` shows on `index.html`.
Each visitor's changes stay in their own browser; **Reset demo data** at the top of any page restores the original sample data.

The pages load the Outfit and Newsreader fonts from Google Fonts and, for PDF downloads, jsPDF from cdnjs.
