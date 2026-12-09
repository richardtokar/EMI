# EMI Cable Challenge

A six-round sorting game where students decide how electromagnetic interference from fluorescent lighting affects fiber optic and copper Cat 6 UTP cable.

**[▶ Play it live](https://richardtokar.github.io/EMI/)** · No install, no login — runs in any modern browser.

![Screenshot of EMI Cable Challenge](.github/screenshot.png)

## What students do

- See a scenario card each round showing a fluorescent light fixture (the EMI source) next to a cable run, either **Fiber Optic** or **Cat 6 UTP**.
- Drag the card into one of two outcome zones, **No adverse effect** or **Poor network performance**. They can also tap the card and then tap a zone, or use Enter/Space on a focused zone.
- Get immediate feedback: the correct zone lights up and a short explanation says why. Fiber carries light, so EMI doesn't affect it; copper carries electrical signals, so EMI can disrupt them.
- Play six rounds (three of each cable type, in shuffled order) while a round counter and score track their progress.
- Finish with a final score out of 6 and a "Remember this EMI rule" summary, then play again.

## Learning objectives

- Students will be able to explain what electromagnetic interference (EMI) is and name a common source of it, such as fluorescent lighting.
- Students will be able to predict how EMI affects copper UTP cabling compared with fiber optic cabling.
- Students will be able to explain why fiber is immune to EMI: it carries data as light, not electrical signals.
- Students will be able to connect EMI near copper cable runs to poor network performance when troubleshooting.

## Exam alignment

- **CompTIA Network+ (N10-009)**
  - 1.0 Networking Concepts: transmission media (copper vs. fiber)
  - 5.0 Network Troubleshooting: interference as a cause of cabling and performance problems
- **CompTIA A+ Core 1 (220-1201)**
  - 3.0 Hardware: copper and fiber cable types and their characteristics
  - 5.0 Hardware and Network Troubleshooting: diagnosing poor network performance on wired connections

## Using it in class

- **Time:** 2–4 minutes. It works well as a warm-up before a cabling lesson or as a quick check right after one.
- **Exit ticket:** after playing, have students write the "EMI rule" from the summary screen in their own words and name one other EMI source they might find in a building.
- **Discussion extension:** ask when shielded twisted pair (STP) would be a reasonable middle ground between UTP and fiber.
- **Checking completion:** there is no completion code. Students screenshot the final score screen.

## Run it locally

Everything is in one `index.html` file.

```bash
git clone https://github.com/richardtokar/EMI.git
cd EMI
# then open index.html in any modern browser
```

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar. Teachers: feel free to use and adapt it with your classes.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.
