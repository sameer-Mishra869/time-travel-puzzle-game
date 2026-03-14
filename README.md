# time-travel-puzzle-game

⏳ Chrono Savior – Time Travel Puzzle Game
Chrono Savior is an immersive, web‑based interactive puzzle game where you manipulate timelines to restore reality. Set across three eras – 1923, 2026, and 2749 – your choices directly affect your chrono‑energy and paradox level, leading to multiple branching outcomes. Complete all base missions to unlock the Premium Nexus and achieve ultimate victory.



✨ Features
Branching Narrative – Each mission offers meaningful choices with immediate resource consequences.

Dual Resource System – Manage Chrono‑Energy (depletes with actions) and Paradox (risk of reality collapse).

Persistent Progress – Your game state (completed missions, purchases, resources) is saved using localStorage.

Achievement Badges – Earn badges for completing past, present, future, all base missions, and the premium mission.

Premium Mission – Unlock the Nexus: Time Prime with a simulated ₹100 purchase (demonstrates monetization).

Hint System – Spend 2 energy to get a contextual clue.

Personalised Experience – Enter your name on the welcome screen; it appears in the game log.

Sci‑Fi UI – Glowing neon effects, animated glitch text, and responsive design.


🛠️ Technologies Used
HTML5 – Structure and content

CSS3 – Styling, animations, and responsive layout

JavaScript (ES6) – Game logic, state management, event handling

localStorage – Persistent data storage

Google Fonts – Orbitron and Rajdhani for futuristic typography

Figma – UI prototyping (design workflow)


🎮 How to Play
Welcome Screen – Enter your name (and optional birth date) to personalise your journey.

Hub – View your resource bars (paradox, energy), achievement badges, and three mission cards:

1923 · CHICAGO – Assassination threat

2026 · NEOTOKYO – Hacker leak

2749 · ORBITAL – Reactor meltdown

Choose a Mission – Click a mission card (costs 5 energy). You’ll see a story description and several choice buttons.

Make Decisions – Each choice changes your paradox and energy. Some lead to success, others to failure.

Use Hints – The 🔮 HINT button gives a clue at the cost of 2 energy.

Return to Hub – After completing or failing a mission, you return to the hub. Completed missions cannot be replayed.

Unlock Premium – After finishing all three base missions (or by purchasing it anytime), the Premium Nexus mission becomes available for ₹100 (simulated payment).


⚙️ Game Mechanics
Resources
Chrono‑Energy (⚡) – Starts at 85%. Decreases with every action. If it reaches 0%, the game ends.

Paradox Level (⏣) – Starts at 22%. Increases or decreases based on choices. If it reaches 90%, reality collapses.

Missions & Stages
Each mission is a directed graph of stages (missionStages object). A stage contains a description and a list of choices. Choices can lead to:

Another stage

Mission success (lights up the corresponding badge)

Mission failure (returns to hub without awarding a badge)

Premium Purchase
The Premium Nexus mission costs ₹100 (simulated). Click BUY NOW in the store panel – a confirmation dialog appears. After purchase, the premium card becomes active.

Achievement Badges
🔴 Past – Completed 1923 mission

🟢 Present – Completed 2026 mission

🔵 Future – Completed 2749 mission

🏆 All Base – Completed all three base missions

💎 Premium – Completed Premium Nexus


🤝 Acknowledgments
Developed as a Semester II mini‑project for B.Tech CSE at ITM Skills University.

Fonts: Orbitron and Rajdhani from Google Fonts.

Inspired by classic time‑travel narratives and puzzle‑adventure games.
