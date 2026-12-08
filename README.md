# Profile Card UI Upgrade

A complete runnable recreation of the supplied 12.9-second video.

## Run locally
No build step or dependencies required.

```bash
python3 -m http.server 8000
```
Open http://localhost:8000

## Video-matched content
- Title: `PROFILE CARD UI UPGRADE` / `HTML | CSS`
- Basic Profile Card
  - Rohan Verma, `@rohanverma`
  - `I create clean digital experiences with modern visuals and usability.`
  - `Simple ideas, better experiences.`
  - LinkedIn, GitHub, Instagram and X social icon rail
- Premium Profile Card
  - `Available for projects`
  - Same name, username and description
  - Skill chips: `UI/UX Design`, `Web Design`, `Frontend`
  - CTA: `Let’s build something meaningful`
  - Social icon rail
- Footer: `FOLLOW FOR MORE UI INSPIRATION`

## Readable source code extracted from the video
The premium HTML panel shows:
```html
<div class="premium-card">
  <div class="premium-photo">
    <img src="5677.jpg" alt="Profile">
  </div>
  <div class="premium-content">
    <div class="availability"></div>
    <h2>Rohan Verma</h2>
    <div class="username">@rohanverma</div>
    <p class="premium-description"></p>
    <div class="skills"></div>
    <div class="premium-cta"></div>
  </div>
  <div class="premium-social">
    <a href="#" class="social-btn"></a>
  </div>
</div>
```
The CSS panel visibly shows:
```css
.premium-card {
  position: relative;
  background: #fff;
  border-radius: 32px;
  overflow: hidden;
  box-shadow: 0 25px 55px rgba(68, 78, 130, 0.14);
}
.premium-visual::before {
  content: '';
  width: 50%;
  background: linear-gradient(135deg, #a64cff, #6377ff 55%, #20b8ef);
  box-shadow: 8px 0 0 rgba(128, 93, 255, 0.12),
              16px 0 0 rgba(41, 191, 238, 0.06);
  transform: skew(12deg, 10deg) scale(1.5);
}
```
The exact small HTML/CSS code panels are not all legible at native resolution. This project retains the clearly readable source structure, wording and style values, and completes the remaining implementation so it runs. It is a reconstruction, not a byte-for-byte copy.

## Assets and integration
The profile portrait is cropped from the supplied video frame and stored locally in `assets/rohan-verma.jpg`.
Social icons link to their platform homepages as placeholders. Replace these with the actual profile URLs. The CTA uses a placeholder email address (`hello@example.com`). No backend or API is connected.
