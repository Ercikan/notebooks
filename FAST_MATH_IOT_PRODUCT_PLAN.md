# Fast Math Arena (IoT + Web) — Product Blueprint

## 1) Clarify the concept
You wrote **"IOT"**. This can mean two valid approaches:

1. **Mainly web app (recommended MVP):** students learn tricks and compete online.
2. **IoT-enhanced app:** same web app plus physical devices (classroom buzzers, LED timers, teacher dashboard screen, NFC attendance cards).

A practical path is to launch the web platform first, then add IoT classroom kits.

---

## 2) Target users
- **Elementary students (ages 7–11):** simple visual tips, short rounds, positive feedback.
- **Intermediate students (ages 12–15):** harder problem sets, more competitive modes.
- **Teachers/parents:** assign practice, view progress, run live competitions.

---

## 3) Core product features

### A) Learn mode (tips + examples)
Organize by topic:
- Multiplication tricks (e.g., ×9 finger method, near-base multiplication).
- Division shortcuts (chunking, compatible numbers).
- Square roots (perfect-square recognition, approximation heuristics).
- Mental addition/subtraction speed methods.

Each tip page should include:
- 60–90 second explanation.
- 3 guided examples.
- 10 quick practice questions.

### B) Practice mode (solo)
- Topic-based drills with adaptive difficulty.
- Timed rounds (30s, 60s, 120s).
- Accuracy and speed feedback.
- Streaks and badges.

### C) Rival mode (multiplayer)
- 1v1 duel.
- Group challenge (class leaderboard).
- Synchronous "live battle" and asynchronous "beat my score" mode.

### D) Scoring model
Because you want score based on **time** and **closeness**, use:

- `base_points` by question difficulty (easy=10, medium=20, hard=30)
- `time_factor = max(0.4, 1 - elapsed_seconds / time_limit_seconds)`
- `closeness_factor = max(0, 1 - abs(user_answer - true_answer) / max(1, abs(true_answer)))`

Final per-question score:

`score = round(base_points * (0.6 * time_factor + 0.4 * closeness_factor))`

Notes:
- Exact answer gives closeness 1.0.
- Near-miss answers still earn partial credit.
- You can set **minimum score 0** to avoid negatives.

---

## 4) Safety and fairness for children
- No public chat for under-13 users (or heavily moderated preset messages).
- Parent/teacher controlled rooms.
- Friendly aliases instead of real names in leaderboards.
- Anti-cheat checks: unrealistic answer speed, suspicious perfect streaks.

---

## 5) Suggested MVP scope (first 6–8 weeks)

### MVP includes
- Student sign-in + profile.
- 3 content areas: multiplication, division, square roots.
- Learn mode + solo practice + 1v1 rival.
- Basic leaderboard by class.
- Teacher panel: create class, invite students, view score trends.

### MVP excludes (phase 2)
- Complex IoT hardware integrations.
- Advanced AI tutor.
- Cross-school tournaments.

---

## 6) Technical architecture (simple and scalable)

### Frontend
- React / Next.js web app.
- Responsive design for tablets and laptops.

### Backend
- Node.js (NestJS or Express) or Python (FastAPI).
- PostgreSQL for users/scores/content.
- Redis for live match state + timers.
- WebSocket for real-time rival mode.

### Optional IoT layer (phase 2)
- MQTT broker for classroom devices.
- ESP32-based buzzer/timer devices.
- Device events ingested by backend API.

---

## 7) Data model (starter)
- `users` (student, teacher, parent roles)
- `classes`
- `tips` (topic, level, content)
- `questions` (topic, difficulty, correct_answer)
- `attempts` (user_id, question_id, answer, time_ms, score)
- `matches` (mode, participants, winner)
- `leaderboards` (period, class_id, rank snapshots)

---

## 8) Engagement design
- Daily mission (5-minute challenge).
- Weekly class cup.
- "Beat your best" personal records.
- Reward consistency, not only rank.

---

## 9) Classroom IoT ideas (after MVP)
- **Smart buzzer pods:** fastest student buzz-in during teacher-led rounds.
- **LED countdown device:** visible timer synced with web match.
- **RFID/NFC cards:** tap-in attendance and instant profile load.
- **Wall display mode:** large live scoreboard for class competitions.

---

## 10) Launch strategy
1. Pilot with one class (20–40 students).
2. Track metrics: session length, accuracy gain, repeat usage.
3. Collect teacher feedback weekly.
4. Expand content bank and difficulty calibration.

Success KPIs:
- 3+ sessions/week per active student.
- 15–25% improvement in timed quiz accuracy after 4 weeks.
- Teacher retention >70% month-over-month.

---

## 11) Immediate next actions for you
1. Confirm whether your priority is **web MVP first** or **IoT-first classroom kit**.
2. Choose your first grade bands (e.g., Grades 3–5 and 6–8).
3. Approve the scoring formula and difficulty tiers.
4. Start with 60 questions per topic (180 total for MVP).
5. Build wireframes for: Home, Tip Lesson, Practice, Rival Match, Teacher Dashboard.

If you want, the next step can be a full **product requirements document (PRD)** plus **database schema and API endpoint list**.
