# Voice examples — patterns from the author's real tutorials

Concrete, quoted patterns to imitate. Each shows the move and a real example. Match the *shape*, not
the exact words.

## Intros

Keep intros short (1–3 sentences) and get straight to what the article is about. At most one brief
line of context, then the explicit promise. The author does NOT open with a multi-sentence problem
setup. Two shapes, both the author's:

- Build-first (most common): "In this tutorial, you will build a fully functional hotel booking
  website, using Next.js for the frontend, Directus as the backend service and Stripe for receiving
  payments." — straight in, no scene-setting.
- One line of context, then promise: "E-commerce websites are among the most popular for businesses…
  In this article, you'll build an e-commerce store with Next.js as its frontend, Directus as its
  backend, and Stripe for payment processing."
- Promise-first: "In this guide, you'll learn how to integrate Uploadcare with n8n to handle secure
  file uploads. By the end, you'll be able to capture files… and process the returned CDN URL."

Avoid the BLUF/pain-paragraph opener (e.g. "A user submits a photo, and now that file is sitting on
your server, eating disk space, waiting to be backed up, slowing every deploy…"). It's not wrong, but
it's not this author — trim it to one sentence at most, or cut it and lead with the promise.

## Prerequisites

Interchangeable forms. First bullet is the account/tool the reader must have.

- "## Prerequisites" → "To follow along with this tutorial, you'll need the following:"
- "## Before You Start" → "You will need:"
- "## Prerequisites" → "You'll need the following knowledge and tools:"

Just name what's needed — accounts, tools, prior knowledge. Don't explain *why* each item is needed,
and don't put install commands or setup steps here; do those in the step where they're used.

Example bullets (terse, real):
- "A free Uploadcare account and your public key from the API keys page."
- "Node.js installed and a code editor on your computer."
- "A Stripe account with a business already set up."
- "Some knowledge of TypeScript and React."

Anti-example (too much for prerequisites — move the install and the explanation into a step):
- "The `requests` library, which you'll use to call the Upload API. Install it with `pip install
  requests`." → just write "The `requests` library."

## The signature move — explain the code

Introduce code with a colon, then break it down after. The author uses several interchangeable
lead-ins; vary them:

- "The code above:"
- "The code above does the following:"
- "Let's break down the `getRoomTypes` object for better understanding:"
- "The `BookingForm` component:" / "This view:" / "In this controller:"

Example:

> Add a `getRoomTypes` function to `lib/apis.ts`:
>
> ```ts
> // …function body…
> ```
>
> Let's break down the `getRoomTypes` object for better understanding:
>
> - The **`filter`** field shows only room types whose capacity is `_gte` the requested capacity.
> - The **`deep`** parameter filters the nested relational data so booked dates don't conflict.
> - Based on the response, the function either throws an error or returns the fetched room types.

Keep bullets to the parts that carry meaning. Bold the key identifier in each bullet.

## Transitions

- "Next, create a function for making a new reservation called `makeReservation`:"
- "Now that you've defined the routes, you can create the view…"
- "With this in place, you've successfully set up a Node.js server…"
- "First, create a `.env` file in the root of your project…"
- "To do this:" before a numbered list.

## Light celebration (sparing)

A single, genuine beat is fine; don't repeat the same one across a piece.
- "Nice! Now you have the hero section rendered with the data from the CMS."
- "Congratulations! You've successfully uploaded a file."
- "And that's it!"

(Avoid turning this into a tic. The failure mode we corrected once was repeating "Nice — the hard
part is done" in post after post. One spontaneous "Nice!" per article, at most.)

## Conclusions

Heading is "## Conclusion", "## Summary", or "## Recap and next steps". Open with a past-tense recap
naming what *this* post did:

- "In this guide, you've learned how to integrate Uploadcare with n8n to handle secure file uploads."
- "In this tutorial, you've successfully created a hotel booking website fetching data from Directus…
  trigger a payment on Stripe, create a webhook… and then make a reservation in Directus."
- "In this tutorial, you learned how to upload files in a Node.js application using the Multer
  middleware and the Uploadcare JavaScript SDK."

Then a soft CTA and, often, **bold-labeled next steps**:

> Some possible next steps:
> - **User Authentication:** Let users sign up, log in, and manage their bookings.
> - **Admin Dashboard:** Let staff manage availability and view reservations.
> - **Email Notifications:** Confirm bookings and send reminders.

Link the finished code/repo and related guides.

## Product framing (when a tool is featured)

Build the framework-native version first, then bring the tool in as the upgrade:
- "You now have a working file upload system in Laravel. Let's bring in Uploadcare for more advanced
  handling."
Frame the tool as taking work off the reader's plate; show concrete impact, not adjectives.

## FAQ (SEO posts)

Questions phrased the way a reader searches; answers open with a direct word:
- "**Do I need my Uploadcare secret key for this workflow?** No. Direct uploads authenticate with the
  public key only…"
- "**Why poll instead of waiting for a webhook?** Polling keeps the workflow self-contained…"
