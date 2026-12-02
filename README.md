# before-you-reject-me
Accessible prototype for the Before You Reject Me hackathon
# Before You Reject Me

An accessible prototype built for the **Before You Reject Me** hackathon (December 2026).

**Live site:** https://sepidehsomeh.github.io/before-you-reject-me/

## The idea

Before You Reject Me is a short, friendly web experience for employers. A blind or partially sighted job seeker shares a link with an employer. The employer opens it and finds quick, practical answers to common worries about hiring someone with sight loss. The goal is to help employers judge candidates on their skills, not their sight loss.

The idea was developed by Radical Recruit and The Cloud Crew with blind and partially sighted people, and funded by Fight for Sight.

## What the prototype does

- **Welcome screen** with a friendly guide character (fox, robot, cat or sunflower) chosen by the job seeker
- **7 employer worries**, each with a short answer, three key points and a practical tip:
  1. "I don't know how a blind person could do this job."
  2. "Specialist equipment will cost too much." (includes Access to Work)
  3. "I'm worried about health and safety."
  4. "Someone will have to look after them all day."
  5. "I might say the wrong thing."
  6. "I don't understand JAWS, NVDA or ZoomText."
  7. "I'm worried about productivity."
- **Key message:** "Judge the skills, not the sight loss", which encourages fair assessment against the job criteria
- **What happens next** page for employers
- **Optional, consent-based form** that would let the candidate know the employer opened the link (in the prototype, nothing is actually sent)
- **Job seeker settings** to choose the guide character, its name and the candidate's first name

## Accessibility

Accessibility was built in from the start:

- Works with a keyboard only (Tab, Shift+Tab, Enter)
- Works with screen readers (NVDA, JAWS, Narrator): clear headings, labelled buttons and form fields, and focus moves to the heading of each new page
- "Skip to main content" link
- High colour contrast and large text
- Atkinson Hyperlegible font, designed for readers with low vision
- Visible focus outline
- Reduced motion for users who turn off animations
- Plain language, short sentences, one idea at a time

## Built with

- HTML, CSS and JavaScript in a single file (`index.html`), with no frameworks
- Hosted for free on GitHub Pages
- Built with the help of AI tools (Claude)

We chose a simple static site because it is quick to build in two days, free to host and easy to test for accessibility. A full version could use a backend (for example Django) to create personal links for each candidate and send real notifications.

## How to run it

Open `index.html` in any web browser. There is nothing to install.

## How to change the content

- **Employer worries and answers:** edit the `W` list inside the `<script>` section of `index.html`
- **Welcome, key message and next steps pages:** edit `views` in the same script
- **Colours and fonts:** edit the variables at the top of the `<style>` section

## Testing checklist

- [ ] Complete the whole journey using only the keyboard
- [ ] Complete the whole journey with a screen reader (Narrator: Ctrl + Windows + Enter)
- [ ] Zoom to 200% and check that nothing is cut off or overlapping
- [ ] Check the site on a mobile phone
- [ ] Submit the form without ticking consent: nothing should be sent
- [ ] Read all content for clarity, tone and spelling

## Measuring impact

We also created an impact dashboard and tracking plan, using **sample data**, to show how the tool's success could be measured. Examples are how many employers open the link, how many reach the key message, and which worries they read most. Only one event would collect personal data, and only with the employer's consent.



## Next steps

- Feedback from lived experience experts at the presentation
- Personal links for each candidate
- Real, consent-based notifications to candidates
- Short real-life examples of blind and partially sighted people at work

## Note

This prototype gives general information only. It is not legal advice.
