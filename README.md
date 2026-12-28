# Nutrafol email templates

Five responsive HTML/CSS email templates for Klaviyo, designed around [nutrafol.com](https://nutrafol.com/).

**[Open the live preview](https://loganrsilvers.github.io/nutrafol-email-templates/preview-and-skills.html)** to see every email with test data, at desktop and phone width, in light and dark mode.

> Unofficial spec work. Not made, approved or endorsed by Nutrafol. Prices and claims were read from nutrafol.com on December 28, 2026.

## The emails

| # | Email | When it sends | Links |
|---|---|---|---|
| 1 | Welcome | After newsletter signup | [Live preview](https://loganrsilvers.github.io/nutrafol-email-templates/preview-and-skills.html#01-welcome) · [Code](01-welcome.html) |
| 2 | Checkout reminder | After an abandoned checkout | [Live preview](https://loganrsilvers.github.io/nutrafol-email-templates/preview-and-skills.html#02-checkout-reminder) · [Code](02-checkout-reminder.html) |
| 3 | Day one | After an order | [Live preview](https://loganrsilvers.github.io/nutrafol-email-templates/preview-and-skills.html#03-day-one) · [Code](03-day-one.html) |
| 4 | Photo window | Day 97 of the money-back guarantee | [Live preview](https://loganrsilvers.github.io/nutrafol-email-templates/preview-and-skills.html#04-photo-window) · [Code](04-photo-window.html) |
| 5 | HSA/FSA campaign | Year-end campaign | [Live preview](https://loganrsilvers.github.io/nutrafol-email-templates/preview-and-skills.html#05-hsa-fsa-campaign) · [Code](05-hsa-fsa-campaign.html) |

The code files contain Klaviyo template tags. Those tags show as plain text in a browser and are filled in when Klaviyo sends the email.

## What's in the code

- **Klaviyo personalization:** if statements, for loops, default filters, date formatting, coupon codes and a catalog lookup
- **Link tracking:** a consistent `utm_content` on every nutrafol.com link, designed to work with Klaviyo's automatic UTM tags
- **Email-safe HTML:** table layouts, inline CSS, Outlook-friendly buttons and columns that stack on phones
- **Dark mode:** styles for Apple Mail and Outlook.com
- **Live text:** headlines, prices and buttons are text, not images

## Full project

[Download nutrafol-email-kit.zip](https://github.com/loganrsilvers/nutrafol-email-templates/raw/main/nutrafol-email-kit.zip) for:

- Reusable modules and the build script
- A second version of each email using Klaviyo universal content blocks
- Segment and Snowflake examples for sending customer data to Klaviyo
- The UTM plan, Figma handoff notes and QA plan
- Automated test results and screenshots

## Testing

All five emails passed 72 automated browser renders across light and dark mode, three screen widths and 12 test customers. They have not yet been tested in Klaviyo, Litmus, Email on Acid or real inboxes.

## Using a template

1. In Klaviyo, go to **Content > Templates** and import one of the numbered `.html` files.
2. Replace the `WELCOME15` coupon name with a real one, and add the approved logo.
3. Match the profile and event property names to your account.
4. Preview with a real customer profile, then send a test.
