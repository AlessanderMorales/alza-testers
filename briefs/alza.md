# Brief: Alza, recorrido de estudiante y de profesor

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission and the context below change. Write your report in English, as
AGENT_BRIEF.md asks, but quote the app's Spanish text exactly as it appears.

## What the app is
Alza is a marketplace to find teachers, academies and institutes in
Cochabamba, Bolivia. Students browse teacher cards by area, topic and zone and
contact them by WhatsApp. Teachers publish a profile, verify their identity and
get one free month of visibility.

## On purpose, not bugs
- The app is **only in Spanish**, whatever the phone's language. Do not report
  missing translations or that the app ignores your locale. Do report Spanish
  text that is cut, overlapping, unreadable or broken by your font size, theme,
  contrast or right-to-left layout.
- This build runs in **demo mode**: all data is fake and nothing reaches a server.
  - Sign in with **any e-mail and any password** (use your persona's test e-mail).
    An e-mail that starts with `coach` (for example `coach.<persona>@example.com`)
    signs in as a teacher; any other e-mail signs in as a student.
  - On sign-up the verification code is **123456**.
  - The identity check camera is simulated: follow the screens, it is not a real camera.
- Never type a real name, phone number, document number or password. Use made-up
  values only.
- The WhatsApp button opens another app or a web page: that is expected. Report it
  only if it does nothing or shows an error inside Alza, then go back to Alza.

## Mission
Pick ONE of the two paths below from your persona id, and spend most of your
budget on it:
- Personas anna, layla, grace, ravi, felipe: **student**. Create an account as a
  student, finish onboarding, choose an area and a topic, filter by zone, open a
  teacher's profile, save a teacher and find it again in saved items, open the
  legal pages (Términos, Privacidad) from the profile settings.
- Personas malik, kenji, lucia, olga, mehmet: **teacher**. Create an account as a
  teacher (`coach.<persona>@example.com`), go through the teacher sign-up and the
  identity check, publish the profile, then look at the home screen, the free
  month notice and "Mi servicio" (edit something and save it).

At the end, if you still have budget, switch role from the profile settings and
look at the other side for a few actions.

Report what blocks or confuses a new user, layout problems at your text size and
theme, and anything that looks broken. A step that worked is not a finding.
