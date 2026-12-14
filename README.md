# Bill Maker

A phone app for making Shreenathji Stone tax invoices. Fill the bill on the phone, tap Preview & PDF, then Share it on WhatsApp or print it. It does not need Excel, an account or a server, and it works without internet once it has been opened.

## Files

| File | What it is |
|---|---|
| index.html | The whole app, with the PDF maker built in |
| manifest.webmanifest, sw.js, icon-192.png, icon-512.png | Let the app go on the home screen and work offline |
| Sample bill 33 (corrected).pdf | Bill 33 remade with the app, for comparison |

## Putting it on the phone (one time, about 10 minutes)

The app has to be opened from a web address so the phone can save bills. GitHub Pages is free and simple:

1. Sign in at github.com and create a new **public** repository, for example `bills`.
2. Click "uploading an existing file" and upload the five app files: index.html, manifest.webmanifest, sw.js, icon-192.png and icon-512.png.
3. Open the repository's Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`, and Save.
4. After a minute the address appears there, like `https://yourname.github.io/bills/`.
5. On your father's phone, open that address in Chrome. Tap the menu (three dots), then **Add to Home screen** or **Install app**.

It now opens like a normal app from the home screen.

What is public: only the app itself, which shows the business name, address, GSTIN and mobile number. Those are printed on every bill anyway. **Bills and party details never leave the phone.** They are stored inside the phone's browser.

## Using it

1. **Settings** (first time only): check the business details, add bank details if you want them printed, and set "Last bill no used" so the next bill gets the right number.
2. **Bill** tab: bill no and date are filled automatically. Type the party name. Once a party has been billed, its name appears as a suggestion and picking it fills the address and GST number.
3. Add items. Picking a material fills its HSN code and the last rate used for that party. The amount is worked out as Qty x Rate.
4. Tap **Preview & PDF**, check the bill, then:
   * **Share PDF** sends it to WhatsApp, Gmail and similar apps
   * **Download** saves it in Downloads
   * **Open / Print** opens it for printing
   The bill is saved in **Saved bills** at the same moment.
5. **Saved bills**: reopen or reshare any bill, start a new bill for the same party, or export a list for the accountant (opens in Excel).

## How the numbers are worked out

* Taxable value of a line = Qty x Rate, rounded to the nearest rupee.
* Total = the sum of the printed line values, so the printed numbers always add up.
* Same state as you (GST starts with 27): CGST 2.5% and SGST 2.5%, each rounded to the nearest rupee.
* Party from another state: IGST 5% is used automatically.
* Amount in words follows the Indian system (lakh, crore).
* The party GST number is checked with the official check digit. Common typing mistakes (letter O for zero, letter I for one) are spotted and a fix is offered.

## Backup

Bills live only in that phone's browser. Clearing Chrome's data or changing phones wipes them. Once a month go to Settings, tap **Save backup file**, and send it to yourself on WhatsApp or Google Drive. **Restore from backup** on any phone brings everything back.

## Changing the layout

All the layout positions are in `index.html`, in the function `drawPage`, measured in millimetres on an A4 page.
