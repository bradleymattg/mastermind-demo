# Fire Time Mastermind Website

A premium 4-page website for the Fire Time Mastermind program.

## Pages

- **index.html** - Landing page with hero, problem/solution, value stack, pricing
- **about.html** - Tim Reed and Matt Bradley bios
- **apply.html** - Application page with Google Form placeholder
- **schedule.html** - Discovery call booking with Calendar placeholder

## Tech Stack

- **HTML5** with semantic markup
- **Tailwind CSS** via CDN
- **Playfair Display** (headings) + **Source Sans 3** (body)
- **Decap CMS** for content management
- **Netlify Identity** for authentication
- **Netlify** for hosting

## Setup

1. Create a new GitHub repository
2. Upload all files to the repository
3. Connect the repository to Netlify
4. Enable Netlify Identity (Project Configuration → Identity → Enable)
5. Enable Git Gateway (Identity → Services → Enable Git Gateway)
6. Invite users via Netlify Identity dashboard

## Placeholders to Replace

### Google Form (apply.html)
Replace the placeholder div with your Google Form embed:
```html
<iframe 
  src="https://docs.google.com/forms/d/e/YOUR_FORM_ID/viewform?embedded=true" 
  width="100%" 
  height="800" 
  frameborder="0">
</iframe>
```

### Google Calendar (schedule.html)
Replace the placeholder div with your calendar embed:
```html
<iframe 
  src="https://calendar.google.com/calendar/appointments/schedules/YOUR_SCHEDULE_ID?gv=true" 
  width="100%" 
  height="600" 
  frameborder="0">
</iframe>
```

Or use Calendly:
```html
<div class="calendly-inline-widget" 
     data-url="https://calendly.com/YOUR_LINK" 
     style="min-width:320px;height:630px;">
</div>
<script src="https://assets.calendly.com/assets/external/widget.js" async></script>
```

### Images
Look for IMAGE PLACEHOLDER comments in the HTML. Replace with actual images:
- Hero image (Tim & Matt or mastermind group)
- Tim Reed headshot
- Matt Bradley headshot
- Testimonial photos

## Color Palette

- **Ember (accent):** #ed7712 (ember-600)
- **Charcoal (dark):** #0d0d0d to #1a1a1a
- **Cream (light text):** #fdf9f3

## Fonts

- **Display:** Playfair Display (serif)
- **Body:** Source Sans 3 (sans-serif)

## CMS Access

After setup, access the CMS at `/admin`

---

*Built for Fire Time Media, LLC*
*January 2026*
