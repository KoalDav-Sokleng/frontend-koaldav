# KoalDav · Peak Performance

KoalDav brings goal planning, daily habits, and personal finances into one workspace. Break a project into milestones, log focused work, build a daily streak, and see how your spending and savings are tracking from the same dashboard.

![KoalDav dashboard with goal progress, daily habits, wallet balance, and budget usage](docs/images/dashboard.png)

The screenshots show the React app from [`feature/profile`](https://github.com/KoalDav-Sokleng/frontend-koaldav/tree/feature/profile), captured locally with Playwright MCP and sample data. Use that branch to run the full app. The default `master` branch has an earlier frontend snapshot.

## What you can do

### Plan projects, trips, and savings

Create a project with a deadline, split it into milestones, and track active, completed, and missed goals. Start a focus timer from a milestone and log the time against it. A milestone can be marked complete once it has at least **60 minutes** of logged focus time. Use the Trip and Saving tabs to set funding targets and track deposits toward them.

| Goal overview | Milestone detail |
| --- | --- |
| ![Project, Trip, and Saving tabs with active goal cards](docs/images/goals.png) | ![Milestone progress with logged focus minutes and Start Focus controls](docs/images/milestones.png) |

### Build habits and grow a sunflower

Create daily habits and check them off as you go. The habit page shows today’s completion rate, current and best streaks, and available freeze tokens. Completing every habit for the day grows the sunflower and advances the garden streak. A freeze can protect the streak on a missed day. The backend calculates garden growth and streak updates. [Habit connection guide](https://github.com/KoalDav-Sokleng/frontend-koaldav/blob/feature/profile/Habit.md) · [Garden and habit rules](https://github.com/KoalDav-Sokleng/Backend-koaldav/blob/master/Habit_Backend.md)

![KoalDav habit garden with streak counts, a freeze control, and today's habit checklist](docs/images/habits.png)

### Manage money and see spending patterns

Set up wallets, create budgets, and record categorized expenses. The finance overview shows wallet balances, budget usage, recent transactions, monthly spending trends, and a category breakdown. Use the Wallets, Budgets, and Expenses tabs to manage the underlying records. [Finance integration guide](https://github.com/KoalDav-Sokleng/frontend-koaldav/blob/feature/profile/Finance.md)

![KoalDav finance overview with wallet balances, expense trends, and spending by category](docs/images/finance.png)

### Stay on top of progress

The dashboard brings active goals, daily habit check-ins, wallet balances, expenses, and savings into one view. Deadline notifications help you spot goals that need attention. The full app includes email-code sign-in, password recovery, profile settings, and light and dark themes.

<details>
<summary>View the sign-in screen</summary>

![KoalDav sign-in with Gmail and password fields](docs/images/sign-in.png)

</details>

## How the app works

After email verification, the dashboard leads to the three main workflows. Feature hooks call the shared API client, and Spring Boot applies the business rules and reads or writes PostgreSQL. The frontend uses the returned data to refresh progress in the UI. [Frontend guide](https://github.com/KoalDav-Sokleng/frontend-koaldav/blob/feature/profile/frontend_guide.md) · [Spring Boot backend](https://github.com/KoalDav-Sokleng/Backend-koaldav)

```mermaid
flowchart TD
    Open([Open KoalDav]) --> Session{Signed in?}
    Session -->|No| Verify[Sign in and verify email code]
    Session -->|Yes| Dashboard[Open dashboard]
    Verify --> Dashboard
    Dashboard --> Goals[Plan goals and log focus time]
    Dashboard --> Habits[Check off habits and grow the garden]
    Dashboard --> Finance[Manage wallets, budgets, and expenses]
    Goals --> API[Send updates to the Spring Boot API]
    Habits --> API
    Finance --> API
    API --> Data[(PostgreSQL)]
```

## Run the full app locally

The frontend uses React, React Router, Vite, Tailwind CSS, and Recharts. Use Node.js 20.19+ on the 20.x release line or Node.js 22.12+. The backend uses Java 21, Spring Boot, Gradle, and PostgreSQL.

1. Clone the [backend repository](https://github.com/KoalDav-Sokleng/Backend-koaldav). Create the `koaldav` PostgreSQL database and configure the backend’s database connection and mail settings for email verification. Start it with `./gradlew bootRun` or `gradlew.bat bootRun` on Windows. The default API host is `http://localhost:8081`.
2. Clone the full frontend branch and install its locked dependencies.

   ```bash
   git clone --branch feature/profile https://github.com/KoalDav-Sokleng/frontend-koaldav.git
   cd frontend-koaldav
   npm ci
   ```

3. Create `.env.local` in the frontend directory and set the API URL.

   ```dotenv
   VITE_API_URL=http://localhost:8081/api
   ```

4. Run `npm run dev` and open <http://localhost:5173>. The development server prints the address it chose. After the backend starts, its [local Swagger UI](http://localhost:8081/swagger-ui.html) lists the API endpoints.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run lint` | Run Oxlint |
| `npm run build` | Build the frontend into `dist/` |
| `npm run preview` | Serve the production build locally |

### Browser preview with Playwright MCP

Register [Playwright MCP](https://github.com/microsoft/playwright-mcp) in Codex, then start a new session to load it. On Windows, use `npx.cmd` if your shell requires it.

```bash
codex mcp add playwright -- npx -y @playwright/mcp@latest
```

With Vite and the backend running, open the local app in the Playwright browser. The gallery uses `/` for the dashboard, `/goal` for projects, `/finance` for spending, and `/habit` for the garden.
