CAMPAIGN IN A BOX - CANDIDATE WEBSITE TEMPLATE (Washington)
===========================================================

WHAT'S IN THIS FOLDER
  index.html   The whole website in one file: design, text and code.
  README.txt   This file.

EDIT IT (15 minutes)
1. Open index.html in a plain text editor (Notepad, TextEdit in plain-text
   mode, or the free VS Code). Do not use Word.
2. Change ONLY the text between "EDIT BELOW" and "STOP EDITING".
   Keep the quote marks and commas; change only the words inside them.
3. palette: "gold", "evergreen", "cascade", or "custom" (custom uses the
   three colors under "colors").
4. Photos: paste a full https:// link to a photo for heroPhoto (wide,
   outdoors in the district) and aboutPhoto (vertical). Leave "" to use
   the built-in artwork.
5. DONATIONS (donateUrl): create a donation page with a processor that
   handles political contributions (WinRed for Republican candidates;
   Anedot for any party or nonpartisan races). Sign up as your committee,
   connect the CAMPAIGN bank account, require name, address, occupation
   and employer, then paste the page link into donateUrl. Set
   donateAmounts to match your page's buttons. Test with a real $1 gift.
   SIGN-UPS (formAction): leave "" and the form opens an email to your
   campaign address. Better: connect a free Google Sheet (steps and
   code below) and paste its Web app URL (ends in /exec) here.
   A Formspree endpoint also works (free plan: 50 submissions a month).
6. REQUIRED BY STATE LAW: paidForBy (your committee name exactly as on
   your PDC C-1) and committeeAddress. They print in the footer.
   Use party: "Prefers ___ Party" for partisan offices, "" if nonpartisan.
7. Replace every sample endorsement, event, stat and video with your
   own. Never publish the sample names.
8. Save, then double-click index.html to check it in your browser.

GOOGLE SHEET FOR VOLUNTEER SIGN-UPS (free, about 10 minutes)
1. Using the campaign's Google account, create a Google Sheet named
   "Volunteer sign-ups".
2. In the Sheet: Extensions > Apps Script. Delete what's there, paste the
   code below, and click Save.
3. Deploy > New deployment > gear icon > Web app.
   Execute as: Me. Who has access: Anyone. Deploy and approve.
4. Copy the Web app URL (ends in /exec) into formAction in index.html.
5. Submit a test sign-up on the live site; a new row should appear.
   If you edit the script later: Deploy > Manage deployments > Edit >
   New version, so the URL stays the same.

----- copy from here -----
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
  var p = e.parameter, all = e.parameters;
  if (sheet.getLastRow() === 0) {
    sheet.appendRow(['Signed up', 'First name', 'Last name', 'Email', 'Mobile',
                     'ZIP', 'Can help with', 'Note', 'OK to text']);
  }
  sheet.appendRow([new Date(), p.first || '', p.last || '', p.email || '',
                   p.phone || '', "'" + (p.zip || ''), (all.help || []).join(', '),
                   p.note || '', p.sms === 'yes' ? 'Yes' : 'No']);
  return ContentService.createTextOutput('ok');
}
----- to here -----

Only text volunteers who checked the text-message box, honor STOP
replies, and include sponsor ID on mass campaign texts.

PUT IT ONLINE
See the "Campaign in a Box" page for step-by-step guides for Netlify,
GoDaddy, Squarespace, Wix, WordPress and others. The simplest: drag this
folder onto app.netlify.com/drop, then connect your domain.

LAUNCH CHECKLIST
[ ] Sponsor ID ("Paid for by...") and address correct
[ ] Party preference shown (partisan races)
[ ] All sample names, events and endorsements replaced
[ ] Donate link tested with a real $1 gift; it reaches the campaign bank
[ ] Sign-up form tested; the test row appears in your Sheet
[ ] Checked on a phone
[ ] No government email, photos taken in government offices, or
    public resources used

Not legal advice. Confirm PDC rules at pdc.wa.gov or (877) 601-2828.
