# How to edit this site

This is a plain website: every page is one HTML file you can read, and all the
text on the site is typed right into those files. There's no admin panel like
Squarespace — the files **are** the site. Edit a file, and once it's saved
("committed") to GitHub, the live site updates itself in a minute or two.

The good news: for 95% of what you'll want to do — fixing a word, changing a
price, adding a photo — you only ever touch one file, right in your web browser
on github.com.

## Which file is which page

| You want to change… | Edit this file |
|---|---|
| Homepage (hero, work cards, about, contact) | `index.html` |
| Restoration page | `restoration.html` |
| A portfolio page | `seating.html`, `tables.html`, `casework.html`, `built-ins.html`, `library-steps.html`, `metalwork.html`, `theater-sets.html` |
| Shop front page | `shop.html` |
| One product | `shop-<product-name>.html` (e.g. `shop-spoon.html`) |
| The nav bar at the top of every page | `partials/nav.html` (see "Nav & footer" below) |
| The footer on every page | `partials/footer.html` (see "Nav & footer" below) |
| Colors and fonts | `styles.css` (the color codes are at the very top) |

## Editing text

1. On github.com, open the repo and click the file for the page you want.
2. Click the **pencil icon** (top right of the file view).
3. Find the sentence you want to change — `Ctrl+F` / `Cmd+F` works — and edit
   it. The text sits between tags like `<p>…</p>` or `<h2>…</h2>`; change the
   words, leave the tags alone.
4. Click **Commit changes** (the green button), then commit again on the
   confirmation screen.
5. Wait a minute or two, then refresh the live site. If you don't see the
   change, do a hard refresh (`Ctrl+Shift+R`, or on a phone: clear the tab and
   reopen).

Two characters to know: in page text, `&amp;` means `&` and `&quot;` means `"`.
Type those codes instead of the bare character and everything stays happy.

## Adding photos

Photos live in `images/originals/`, sorted into one folder per page (e.g.
`images/originals/furniture-repair/` feeds the restoration page).

1. On github.com, navigate into the right folder under `images/originals/`,
   then **Add file → Upload files**. Drag your photos in (straight off your
   phone is fine) and commit. Avoid spaces and punctuation in filenames —
   `new-walnut-table.jpg` is perfect.
2. Edit the page and add one line where the other gallery photos are:

   ```html
   <figure><img src="images/originals/furniture-repair/new-walnut-table.jpg" alt="A restored walnut side table" loading="lazy"></figure>
   ```

   The `alt` text is a short description — it's what search engines and screen
   readers see, **and it's the caption shown under the photo when someone
   clicks to enlarge it**, so it's worth writing a real sentence.
3. That's it — the photo shows up immediately. When you get a chance, run the
   build script (next section) or ask Claude to; it makes a smaller
   fast-loading copy of your photo and points the page at it. Until then the
   page just loads the full-size original, which works but is slower.

To swap a photo that's already on a page, upload the new one and change the
filename inside the `src="…"` of the existing line.

## The build script (the site's only "machinery")

`tools/build.py` does two chores:

- copies the shared nav bar and footer from `partials/` into every page, and
- makes fast-loading copies (in `images/web/`) of any full-size photos you've
  added, then points the pages at them. Your originals are never touched.

Run it from the repo folder on a computer with Python:

```sh
pip install Pillow        # first time only
python3 tools/build.py
```

…or just ask Claude: *"run the build script and commit"*. Nothing on the site
breaks if you forget to run it — things are only slightly slower or, for a nav
edit, not yet copied to every page.

## Nav & footer (the bars on every page)

The top nav and the footer appear on all 27 pages, but you only edit them in
**one place**: `partials/nav.html` and `partials/footer.html`. After editing,
run the build script (or ask Claude) — it stamps your change into every page.
Please don't edit the nav directly inside a page; the next build run would
overwrite it.

## The photo viewer

Clicking any photo on a page opens it large in the middle of the screen, with
arrows to step through every photo on that page and an X to close (the Esc key
and the ← → keys work too, and you can swipe on a phone).

There is nothing to switch on — `lightbox.js` is pulled into every page by the
shared footer, so **any photo you add later gets this automatically**. The one
thing to know: photos that are themselves links — the work cards on the
homepage and the product cards in the shop — deliberately keep taking you to
their page instead of enlarging.

## The contact form

The "Get in touch" buttons all lead to `contact.html`. Submissions are
delivered by [FormSubmit](https://formsubmit.co) (free, no account) straight to
**maxgrossman@outlook.com** — the address appears twice in `contact.html` (once
in the form's `action`, once in the script below it), so change both if your
email ever changes.

The very first submission won't arrive as a message: FormSubmit instead emails
you a one-time **"activate this form"** confirmation. Click it once and every
submission after that lands in your inbox. Worth doing yourself right after the
site goes live — submit the form once as a test and click the confirmation.

## Changing the logo

The nav shows `images/logo-mark.png`, which is generated — don't edit it by
hand. Upload the new drawing to `images/` (black on white is fine, transparency
not needed) and run:

```sh
python3 tools/make-logo.py "images/your-new-drawing.png"
```

That knocks out the white background, tints it the site brown and writes
`images/logo-mark.png` at the right size. It also prints how wide the mark
will sit in the nav — if that grows a lot, check the nav still fits on a
phone, since the bar is tight at small widths.

Keep detail in mind: anything thinner than about 3% of the drawing's height
disappears at nav size. The thin line under the table top is the first thing
to go.

## Shop changes

- **Change a price:** a price lives in **four** places and all four must agree.
  On the product's page (`shop-<name>.html`):
  1. the visible price, `<div class="mg-price-lg">$25.00</div>`
  2. the checkout amount PayPal actually charges,
     `<input type="hidden" name="amount" value="25.00">`
  3. `data-price="25.00"` on the same form — this is the figure quoted in the
     order email if PayPal checkout is ever switched off

  then 4. the price on its card in `shop.html`. (Also on `index.html` if the
  product is one of the three featured there.)

  Changing only the visible price is the dangerous mistake: the page would
  advertise one price while PayPal charged another.
- **Retire a product:** delete its card from `shop.html`. The product page can
  stay (dead pages hurt nothing) or be deleted too.
- **New product:** copy an existing product page's contents into a new file
  named `shop-your-new-thing.html`, change the title, photos, price and
  description, and add a card for it in `shop.html` (copy a neighboring card
  block and adjust). Easiest done by asking Claude.

## When in doubt

Open a Claude Code session on this repo and say what you want in plain English
— "raise the spoon price to $30", "add these five photos to the tables page",
"reword the about section". It can make the edit, run the build, and show you
the result before anything goes live.
