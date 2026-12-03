# A Sweet Pause

The website for A Sweet Pause: brown butter cookies, baked to order in Ann Arbor.

It's plain HTML, CSS and JavaScript with no build step.

- `index.html`: the page
- `css/style.css`: colors, fonts and layout
- `js/main.js`: works out whether ordering is open right now
- `js/order.js`: the order form, which sends orders to the Google Form
- `assets/`: logo and photos

## See it on your computer

In this folder, run:

```
python3 -m http.server
```

Then open http://localhost:8000.

To see the page when ordering is closed, open http://localhost:8000/?preview=thu-11:00.

## Change the flavors

The Google Form question "Build your box" is a grid: one row per flavor, each
answered 0, 6 or 12. The website shows the same three choices on each flavor card
and sends one answer per row, so a flavor nobody picked is sent as 0.

To swap a flavor, change it in three places:

1. In the Google Form, rename the grid row (or add one).
2. In `index.html`, find `BUILD YOUR BOX` and edit that flavor's card: the photo,
   the name, the note, and the `data-flavor` key.
3. In `js/order.js`, update the matching entry in `FLAVORS` so the key and the
   `entry.` ID line up with the form.

Every row of the grid is required, so each flavor needs an entry in `FLAVORS`.
A row in the form with no entry here would make Google reject every order.

To find a new row's `entry.` ID: open the form, view the page source, search for
`FB_PUBLIC_LOAD_DATA_`, and look for the row label.

Box sizes live in `TOTALS` in `js/order.js`, keyed by how many cookies are in the
box: 6 for $15, 12 for $25, 18 for $37. The answers there must match the "Your
order total" choices in the form exactly. Any combination of flavors that adds up
to one of those sizes can be ordered; anything else is refused before sending.

No photo of a new flavor yet? Put this in place of the `<img>` on its card:

```html
<span class="flavor-photo flavor-photo--soon" aria-hidden="true">&#10022;</span>
```

(The CSS for that shape was removed when the pair layout went away. Add a circle
back, or crop a photo first.)

Flavor photos match each other: close and square around the cookie on the white
plate. Crop it square in the Photos app and export it into `Photos/`, then run
this from the project folder:

```
sips -s format jpeg -s formatOptions 80 -Z 480 Photos/NEW.jpg --out assets/img/flavor-NEW.jpg
```

Some iPhone photos are stored sideways with a tag that says which way is up, and
some tools drop that tag and leave the picture on its side. To check a photo
before using it, compare what the file holds with how it is meant to show:

```
sips -g pixelWidth -g pixelHeight Photos/NEW.jpg
mdls -raw -name kMDItemPixelWidth Photos/NEW.jpg; echo; mdls -raw -name kMDItemPixelHeight Photos/NEW.jpg
```

If those two disagree, the photo is one of those, and the crop needs turning:
`sips -r 90 crop.jpg --out upright.jpg` (use 270 if 90 turns it the wrong way).

## The holiday greeting

Under the photo of the stacked cookies is a caption. The second line,
"Happy holidays from Ann Arbor", is seasonal: in `index.html`, find
`HOLIDAY GREETING` and change that line or delete it when the season turns. The
first line names the flavors in the photo, so it changes when the photo does.

## The hero and link preview

Both come from the same photo. `assets/img/hero-winter-600.jpg` and
`-1200.jpg` are square, for the circle on the front page.
`assets/img/og-share.jpg` is 1200x630, and is what shows up when the site is
sent in a text message. Keep that filename when you change it.

## Change the ordering days

The days and times live at the top of `js/main.js`. The same times are written in the short list at the top of the Order section in `index.html` (look for `ORDERING DAYS`), so update both.

## When a week sells out

At the top of `js/main.js`, set `SOLD_OUT_THROUGH` to this week's Saturday date, then publish:

```js
var SOLD_OUT_THROUGH = "2026-12-12";
```

Ordering closes right away, and the cookies stay on the page as a menu. It opens again on its own on Sunday at 8 AM, so there's nothing to switch back. Setting it to `""` reopens ordering immediately.

If the next Sunday is a week off, the sold-out message would send people back too
early, so check that `MESSAGES.full` in the same file names the right date.

Don't only close the Google Form. People would still see the form on the site, and their orders wouldn't arrive.

## Taking a week off

For a week you already know about, like travel or a holiday, add it to `TIME_OFF` at the top of `js/main.js`:

```js
var TIME_OFF = [
  {
    from: "2026-12-19",
    to: "2026-12-26",
    message: "No cookies this week: I'm away for the holidays. Ordering opens again Sunday, December 27 at 8 AM."
  }
];
```

- **from**: the Saturday before ordering would have opened.
- **to**: the Saturday after the delivery you're skipping.
- **message**: shown in place of the ordering status. Say when ordering comes back.

Ordering closes itself on those dates and opens again afterwards, so there's nothing to switch back. Add as many as you like, separated by commas. Old ones can stay or be deleted.

To check a week off, add the date to the address: http://localhost:8000/?preview=2026-12-22

## How the order form works

The form sends each order to the Google Form, so orders show up in Google Forms and its spreadsheet as before. The question IDs and answer text live in `js/order.js`. If you change a question in the Google Form, update that file to match.

The website can't tell whether Google accepted an order: the browser isn't allowed
to read Google's reply, so a rejected order would still show the thank-you screen.
After any change to the form, place a test order, check that it arrives, then
delete it.

To check the website against the form without touching the spreadsheet, compare
`entry.` IDs and answer choices: open the form's page source and search for
`FB_PUBLIC_LOAD_DATA_`, which lists every question ID and option.

## The contact form

Messages from the "Say hello" form are emailed to sophiechongg@gmail.com through FormSubmit (formsubmit.co), a free service with no account.

**It needs a one-time activation before messages arrive.** Send a message through the form. FormSubmit emails sophiechongg@gmail.com an "Activate Form" link. Click it, then send the message again. Early messages may land in spam; mark them "not spam". If FormSubmit asks for activation again after the site is published, click the new link once more.

To change the address, edit `SEND_TO` at the top of `js/contact.js`.

## Change the logo

The logo is `assets/logo.png`. If you replace it, also remake the small browser tab and iPhone icons:

```
sips -Z 32  Photos/Sticker.png --out assets/favicon-32.png
sips -Z 180 Photos/Sticker.png --out assets/apple-touch-icon.png
```

## Publishing changes

The site lives at https://asweetpausebakery.com. It's hosted for free on GitHub Pages from the `sophiechongg/asweetpause` repository.

After you change anything, open GitHub Desktop, write a short summary, click **Commit to main**, then **Push origin**. The live site updates in a minute or two.

## The domain

`asweetpausebakery.com` is registered at Namecheap (auto-renews yearly). The `CNAME` file in this folder tells GitHub Pages to use it, so don't delete that file.

Namecheap → Domain List → Manage → Advanced DNS has these records:

| Type | Host | Value |
|---|---|---|
| A Record | @ | 185.199.108.153 |
| A Record | @ | 185.199.109.153 |
| A Record | @ | 185.199.110.153 |
| A Record | @ | 185.199.111.153 |
| CNAME Record | www | sophiechongg.github.io |
