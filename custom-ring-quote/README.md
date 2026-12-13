# Custom engagement ring quote quiz

A single file (`index.html`) that you can put on any website: Shopify, WordPress, Wix, Squarespace or custom.

**Flow:** Welcome → 9 visual questions → animated "designing your ring" → price estimate → contact form (email / text / both, discount-code opt-in, SMS consent) → thank-you page that explains the 5-step custom process.

## 1. Edit the settings (top of the `<script>` in index.html)

| Block | What to change |
|---|---|
| `CONFIG` | Brand name, whether the price shows before or after contact info (`showPriceBeforeContact`), Zoho connection |
| `PHOTOS` | Paste an image URL next to any key to replace that placeholder |
| `PRICING` | Stone price per carat (lab/natural), shape multipliers, setting base prices, metal multipliers, ± range |
| `Q` | Questions, options, descriptions and tips |
| `PROCESS` | The 5 steps shown on the thank-you page |

## 2. Photo list (what to shoot / source)

Each placeholder on screen describes the photo it needs. Recommended: square 800×800 JPG/WebP, same background on every photo in a question.

- `hero`: close-up of a finished custom ring on a hand, soft natural light, vertical 4:5
- `style-*` (6): solitaire, halo, hidden halo (side profile), three stone, pavé band, vintage
- `shape-*` (8): loose diamonds, top view on white: round, oval, emerald, cushion, pear, radiant, princess, marquise
- `stone-*` (2): lab-grown with certificate; natural with loupe/GIA certificate
- `metal-*` (5): plain bands in 14k yellow, white, rose, 18k yellow, platinum
- `proc-1…5`: consultation, CAD render on laptop, wax/resin model, jeweler at the bench, ring in gift box

Upload images to your website's media library (or Shopify Files) and paste the URLs into `PHOTOS`.

## 3. Put it on the website

**Easiest (any platform):** host `index.html` (e.g. Shopify Files, your web host, Netlify) and embed it:

```html
<iframe id="ringQuiz" src="https://YOUR-HOST/custom-ring-quote/index.html" style="width:100%;border:0;min-height:900px"></iframe>
<script>
addEventListener("message",e=>{if(e.data&&e.data.type==="ringQuizHeight")document.getElementById("ringQuiz").style.height=e.data.height+"px"});
</script>
```

The quiz sends its height to the page so the iframe grows with the content.

## 4. Connect to Zoho CRM (Contacts)

Quiz submissions go into **Contacts**, not Leads. These custom fields were created in Zoho CRM > Contacts:

| Zoho field (API name) | Type | Filled with |
|---|---|---|
| `Contact_Source` | picklist | Always **"Ring Price Quiz"**: filter or report on this to see every quiz contact |
| `Quiz_Ring_Style`, `Quiz_Diamond_Shape`, `Quiz_Diamond_Type`, `Quiz_Carat`, `Quiz_Metal`, `Quiz_Budget`, `Quiz_Timeline`, `Ring_Size_Known` | picklist | The quiz answers (picklist values match the quiz options exactly) |
| `Preferred_Contact` | picklist | Email / Text / Both |
| `Discount_Opt_In`, `SMS_Consent` | checkbox | true / false |
| `Quiz_Estimate` | text | e.g. "Lab-grown: $2,300–$3,100" |
| `Quiz_Notes` | text area | Their optional notes |
| `Quiz_Submitted` | date-time | When they submitted |
| `Quiz_Page_URL`, `UTM_Source`, `UTM_Medium`, `UTM_Campaign` | text | Where they came from (page + ad tracking) |

Standard fields used: `First_Name`, `Last_Name`, `Email`, `Phone`.

**Connect with Zoho Flow:**
1. Zoho Flow → Create flow → Trigger: **Webhook** → copy the URL.
2. Action: **Zoho CRM → Create or update module entry → Contacts**, match on Email, and map each webhook field to the Zoho field of the same name.
3. Optional: send the quote email, add a tag, notify a salesperson.
4. In `CONFIG.zoho` set `mode: "webhook"` and paste the URL into `webhookUrl`.

Note: the new fields exist in the CRM but are not yet placed on the Contact page layout. Add them in Setup → Modules and Fields → Contacts → Layout (drag them into a "Ring Quiz" section) so your team can see them on each contact.

While `mode` is `"off"` the quiz runs in demo mode and prints the data to the browser console.

## Notes
- The SMS consent text is a common template, not legal advice; have it checked for your state/country.
- Prices are placeholders; set your own in `PRICING` before going live.
