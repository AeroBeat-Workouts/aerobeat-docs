# Social Crews (Guilds)

!!! note "Status (2026-12-01)"
    Planned, not built. The game has no crews, chat, friends, multiplayer or leaderboards. The only shared numbers today are anonymous **community totals** (weekly athletes, plays, minutes and punches, globally and per playlist, song or country). They are live in the API (`GET /v1/community`, see [Generated Chart Service API](../../architecture/generated-chart-service-api.md)) but not shown in the game. See [AeroBeat status](../../architecture/status-2026-11.md).


Crews are the social backbone of AeroBeat. They allow athletes to form communities, compete on private leaderboards, and find workout partners.

## 1. Philosophy

*   **Community First:** Crews are about belonging, not just competition.
*   **Accountability:** Crews provide a structure for athletes to motivate each other, share workouts, and celebrate milestones together.
*   **Open Access:** While creating a Crew is a paid-tier perk, *joining* one is free for everyone. This prevents the community from fracturing into "Paid vs Free" groups.

## 2. Structure & Roles

### A. Creation (The Founder)

*   **Requirement:** Must be on the **paid** tier (AeroBeat Premium).
*   **Cost:** None (included in the paid tier).
*   **Limits:** One Crew ownership per account.

### B. Identity

*   **Name:** Unique string (e.g., "Neon Runners"). Max 24 chars.
*   **Tag:** Unique 3-4 character ticker (e.g., `[NEON]`). Displayed next to member names.
*   **Banner:** Customizable background color/pattern for the Crew page.

### C. Roles
1.  **Captain (Owner):** Can manage settings, kick members, promote officers.
2.  **Officer:** Can invite/kick members, update the "Message of the Day".
3.  **Member:** Can view private leaderboards and chat.

## 3. Features

### A. Private Leaderboards

Once song leaderboards exist (planned), each one gets a "Crew Filter". This allows members to compete specifically against their friends rather than the global top 10.

### B. The Gym (Hub)

A dedicated UI page for the Crew.

*   **Message of the Day (MOTD):** Pinned announcement from the Captain. This is the primary way to **specify workouts** for the group to focus on for the week.
*   **Roster:** List of members and their online status.
*   **Activity Feed:** "UserX just set a new PB on SongY!" Members can click a **"Kudos"** button to congratulate each other, fostering accountability.

### C. Connectivity

AeroBeat has no multiplayer sessions or lobbies, so there is nothing to join yet. If shared sessions are ever built, crew members should stand out so friends can find each other.

### D. Capacity

*   **Level 1:** 50 Members.
*   **Expansion:** Crews can level up by earning collective [Workout Points](../economy/currency.md) (planned), unlocking higher caps (up to 500).

## 4. Moderation & Safety

To prevent toxicity, strict rules apply to Crew metadata.

*   **Profanity Filter:** Names and Tags pass through a strict server-side filter.
*   **Reporting:** Players can report a Crew for offensive content.
*   **Sanctions:**
    *   *Strike 1:* Name reset + Warning.
    *   *Strike 2:* Disbandment + Captain Ban.

## 5. Technical Implementation

### Database Schema (Concept)

```sql
TABLE Crews (
    id UUID PRIMARY KEY,
    name VARCHAR(24) UNIQUE,
    tag VARCHAR(4) UNIQUE,
    owner_id UUID REFERENCES Users(id),
    level INT DEFAULT 1,
    xp BIGINT DEFAULT 0
);

TABLE CrewMembers (
    crew_id UUID REFERENCES Crews(id),
    user_id UUID REFERENCES Users(id),
    role ENUM('member', 'officer', 'captain'),
    joined_at TIMESTAMP
);
```

### Paid-tier logic
*   **Creation:** API checks the athlete's tier before `INSERT INTO Crews`.
*   **Lapse:** If a Captain's paid tier ends, the Crew **remains active**. They just cannot edit settings (Name/Tag) until they renew. They do *not* lose ownership.