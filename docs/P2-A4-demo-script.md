# ReadUp — P2-A4 three-minute demonstration (180s)

Team 5 — Shreenjoy Sengupta, Pranay Varanasi, Anishka Khurana · INFO 490.

Mapped to the four blocks A4 requires. Spoken words in quotes; `[ ]` lines are what is on
screen. Pace ≈ 150 wpm. Total ≈ 430 spoken words, which leaves room to breathe.

**The brief says the video must show the working product, not slides.** There is no title
card and no team introduction — the landing page is the first frame.

---

## Before recording

1. `python manage.py migrate && python manage.py seed_demo && python manage.py runserver`
2. **Set `GROQ_API_KEY`** in `.env`. Without it the assistant falls back to the rule-based
   generator, which is honest but does not demonstrate AI — and block 3 is graded on
   exactly that.
3. Sign in as `tutor` / `readup12345` and run one full session first, so the demo data looks
   lived-in and you know which answers are correct.
4. Browser at 1340px, notifications off. Do one timed dry run.

---

## 1. Startup overview — 0:00–0:30

`[ Landing page ]`

> "This is **ReadUp**. One-to-one tutoring is one of the most effective things in education,
> and almost nobody can afford it at scale. Volunteer programs fill the gap — but their
> tutors work from paper worksheets, and when a child changes tutor, that history is lost.
>
> ReadUp is built for those volunteers. It fits every question to the child in front of
> them, and it keeps the record when the tutor changes. Our pilot partner teaches English
> free to children aged seven to thirteen."

---

## 2. Live product demonstration — 0:30–1:45

`[ Sign in as tutor → My students ]`

> "Tutors hold the accounts. Children never sign up and never type personal information.
> Asha signs in and sees only her own students — and that is enforced in the queryset, not
> in the template, so putting another tutor's student ID in the URL returns a 404, not a
> hidden page."

`[ Open a student profile ]`

> "Here is Arjun. His level in each skill is computed from his attempt history rather than
> stored, so the dashboard and the quiz engine cannot disagree about the same child."

`[ Start session → the practice screen ]`

> "Starting a session. One question, four choices, and the instruction repeated in Hindi,
> his home language. No timer, no score, no account."

`[ Answer several questions — let the level move ]`

> "He answers. Three correct in a row moves him up a level; two misses move him down. Every
> attempt stores the level it was asked at **and** the level the engine moved to, so the
> adaptation is auditable afterwards."

`[ Session summary ]`

> "The summary: accuracy, the level change, and every question tagged with the level that
> was actually served."

---

## 3. AI integration — 1:45–2:30

`[ Lessons → + Draft with assistant ]`

> "The AI sits in lesson authoring, deliberately off the child's path. A tutor pastes a
> passage."

`[ Paste the passage → Draft questions ]`

> "The assistant reads it, estimates a reading level, drafts four questions with four
> choices each, and writes the instruction line in all four home languages.
>
> Every draft is structurally validated — exactly four choices, exactly one correct — and
> anything malformed is dropped rather than repaired. Then the tutor reviews and edits
> before a single thing saves. Nothing the model writes reaches a child unread."

`[ Edit one field → Save lesson → it appears in the bank ]`

> "And if the API fails, times out, or there is no key at all, it falls back to a
> rule-based generator and says so on screen. The lesson still saves."

---

## 4. Final product status — 2:30–3:00

`[ Progress dashboard ]`

> "What works: the full session loop, the lesson bank, the assistant with every failure
> path tested, the dashboard, a JSON API and a CSV report. Sixty-five tests, reproducible
> from a clean clone in four commands.
>
> What does not: we validate that a translation **exists**, not that it is any good, and
> none of us reads all four languages. So the next thing we build is a
> flag-this-translation control, so the tutors who *do* read Bengali and Gujarati can
> correct the bank for everyone."

---

## Timing budget

| Block | Window | Seconds | Words |
|---|---|---|---|
| 1 Startup overview | 0:00–0:30 | 30 | ~78 |
| 2 Live demonstration | 0:30–1:45 | 75 | ~185 |
| 3 AI integration | 1:45–2:30 | 45 | ~112 |
| 4 Product status | 2:30–3:00 | 30 | ~77 |
| **Total** | | **180** | **~452** |

Hard ceiling is 3:00. If a take runs long, cut from block 2 — the queryset-authorization
line is the first to go, since the README covers it.
