# Hoop it 🏀

**A gamified, phone-first web app that turns a brand-new fan into someone who can hold their own in an NBA conversation, in about five minutes a day.**

[**▶ Try the demo**](https://mj20dec.github.io/hoop-it/) · works best on a phone · add it to your home screen to install it

![Five Hoop it screens: daily game plan, brief, quiz, team picker and team view](docs/hero.png)

> **Demo mode.** This is a frozen portfolio snapshot: scores, standings, stories, quiz questions and schedules are fixed at **December 2, 2026**, and the app's clock is frozen there too, so every upcoming game stays open for predictions. Pick any of 8 featured teams and the team tab, home card and prediction game adapt to it. In the version I use day to day, a scheduled job checks the news each morning after games and refreshes everything.

---

## The user

**New fans who want to join the conversation, not become analysts.** The first user was me: an MBA student who had played basketball but never followed the league. I wanted to keep up without spending an hour a day on box scores and highlight shows.

| What they want | What gets in the way |
|---|---|
| Say something smart about last night's game | Coverage assumes you already know the players, the rules and the storylines |
| Know what matters right now (Cup, trade deadline, playoffs) | The season is 82 games long and news moves fast |
| Build a habit that sticks | Learning a sport from scratch is a cold start with no early wins |

**Job to be done:** *"When basketball comes up at lunch, help me have something real to say, and understand why it matters."*

## The problem

Existing sports apps are built for fans who already care. They lead with scores and stats and skip the *why*. Beginner explainers exist, but they are evergreen and don't connect to what happened last night, which is what people actually talk about. Nothing bridges **"what happened"** to **"what it means"**

## The core loop

```
 Read the 2-minute brief ──► Take the 3-question quiz ──► Play the shootout
        ▲                     (right answers = money balls)   (money balls = bonus shots)
        │                                                              │
        └────── Come back tomorrow ◄── Earn XP, keep the streak, log a learning day
```

1. **Brief (2 min):** three stories from last night and one stat worth knowing, each with the slang and the concept behind it explained in plain language.
2. **Quiz (1 min):** "Why it matters" questions built on real results. A fact sets the scene, and you pick what it *means*. Questions retire after seven days so the quiz always feels current.
3. **Shootout (1 min):** a 60-second arcade shooting game. Each right quiz answer becomes a gold **money ball** worth extra points, so learning feeds play.
4. **Learning days:** any day with the quiz or a Rookie camp lesson done counts as a learning day. The home screen shows this week's tally (Mon to Sun), which is also the product's north star.

### Game systems

- **XP and six levels:** Rookie → Sixth Man → Starter → All-Star → MVP → Hall of Famer. The thresholds (1,500 / 6,000 / 16,000 / 30,000 / 45,000 XP) follow the NBA calendar, so a daily user reaches All-Star around All-Star Weekend and Hall of Famer around the Finals.
- **Daily streak with a weekly timeout:** missing a day uses your one timeout for the week instead of breaking the streak. Life happens, and a broken streak is the top reason people quit habit apps.
- **Six badges** with basketball names: Triple-double (brief + quiz + shootout in one day), Buzzer beater, Hot hand, Sixth Man of the Year (7-day streak), Film room (10 concepts learned) and Camp graduate.
- **Rookie camp:** 20 two-minute lessons over four weeks (game basics, box scores, the league map, strategy and culture) for the evergreen knowledge the daily brief assumes.
- **Pick your team:** choose from 8 featured teams (Spurs, Knicks, Lakers, Warriors, Celtics, Thunder, Heat, 76ers). Each gets its own record, last five games, star player stats, recap, storylines and rivals, plus next games in *your* time zone. The other 22 teams show a "coming soon" note.
- **Prediction game:** pick the winner and one prop for your team's star (points, assists, threes, rebounds or blocks, depending on the player). It's a low-stakes way to learn what an over/under is.
- **Ask the coach:** plain-language answers to "what does that mean?" questions. In this demo it falls back to a built-in glossary.

## Design choices

| Decision | Why |
|---|---|
| **Mobile-first, installable (PWA)** | The habit happens on a phone, on the way to class. One tap from the home screen beats opening a browser. |
| **16-bit arcade look on a hardwood court** | It feels like a game, not homework. The pixel type is only for titles and big numbers, so body text stays readable. |
| **One "next step" at a time** | A single gold dot points to the next thing to do. A daily three-step game plan replaced a busy dashboard after a design review. |
| **Context over stats** | Every story explains the slang and the concept behind it, so a new fan understands what happened and why it matters. |
| **Questions ask "why," not "what"** | Recall of scores fades. Understanding why a road record or a rest day matters carries over to the next conversation. |
| **Original art only** | Every graphic (player silhouettes, icons, court, ball) is hand-made SVG or pixel art. No league or team logos. |
| **Progress saves locally, with no sign-up** | Zero friction on day one. Progress stays in the browser. |

## Success metrics

**North star: weekly active learning days**, the number of days per week a user finishes the daily quiz or a Rookie camp lesson. It counts real learning rather than app opens, and the app shows it on the home screen. Target: 4 per week per active user.

**Long-term quality metric: knowledge retention rate**, the share of concepts answered correctly when they come up again 7 or more days later. Learning days measure the habit; retention shows whether the learning sticks.

| Layer | Metric | Why it matters |
|---|---|---|
| Habit | D1 / D7 / D30 retention, streak length, timeout use | Following a season is a months-long habit |
| Engagement | Daily loop completion (brief + quiz + shootout) | Shows whether the core loop is the right size |
| Learning | Quiz accuracy over time, Rookie camp completion | XP should reward learning, not just showing up |
| Outcome | Weekly active learning days (north star) | Steady learning is what turns a new fan into someone who can follow the league |
| Quality | Knowledge retention rate (correct on a repeat 7+ days later) | Proves the knowledge lasts, not just that people showed up |
| Guardrail | Session length under 6 minutes, brief freshness | It has to stay a light daily habit, and stale news breaks trust |

## How it was built

- **One HTML file** with vanilla JavaScript and CSS: no framework and no build step. It loads instantly on a phone.
- **Content pipeline:** a daily scheduled job checks results, standings and injuries with web search, then rewrites the data constants (brief, quiz, team, schedule). Every fact carries a source link.
- **Iteration:** shipped as v1 in a day, then went through 15+ versions driven by reviews from my own use: a UI and declutter review, an "NBA expert" content review (which led to Rookie camp and "why it matters" questions), and a PM assessment of the loop and metrics.
- Built with Claude as the engineering and content partner. I owned the product calls: user, scope, loop, metrics and every feature approval.

## What's next

- **Event logging**, so the metrics above can be measured instead of estimated
- **Spaced review** of missed questions and camp concepts
- **Push reminders** for the morning brief and streak protection
- **All 30 teams** in the team picker, refreshed daily
- **Testing with 5 to 10 classmates** to validate the north star and measure retention

## Run it locally

```bash
git clone https://github.com/mj20dec/hoop-it.git
cd hoop-it
python3 -m http.server 8000   # then open http://localhost:8000
```

---

*Fan project for learning purposes. Not affiliated with or endorsed by the NBA or any team. Team and player names are used only to describe real games.*
