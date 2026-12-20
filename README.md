# STINK KART WARS

Open-world vehicle combat RPG in the browser — **fully playable**.

Stinky drives the Bandana Drifter across a ZeroVerse battlefield: quests, tanks, artillery, castles, stink weapons, and Warlord Reek.

## Play (local)

```bash
npm install
npm run dev
```

Open **http://localhost:8080**

| Control | Action |
|--------|--------|
| **W / S** | Gas / brake |
| **A / D** | Steer |
| **Q** | Stink Cloud |
| **E** | Ooze Overdrive |
| **R** | Sprint |
| **Space** | Jump / stomp |
| **Esc** | Pause |

Mobile: on-screen stick + action buttons.

**Tip:** Click the game canvas once so the browser captures keyboard focus.

## Build

```bash
npm run typecheck
npm run build
npm run preview   # serves production build on :8080
```

## Stack

- React 19 + TypeScript + Vite + TanStack Start
- Three.js (WebGL battlefield, vehicles, combat)
- Tailwind CSS v4
- Optional PGLite / Better Auth (gameplay does not require accounts)

## Security / OPSEC

- **No secrets** are committed. Use `.env.example` as a template only.
- Settings (keybinds, volume) store in **browser `localStorage`** only.
- Do not commit `.env`, tokens, or deploy credentials.

## License

[MITNC-1.0](LICENSE-MITNC) (LicenseRef-MITNC-1.0) for eligible original software; retained MIT grants: [LICENSE](LICENSE).

MITNC-1.0 applies only to eligible original game-engine software and technical tooling to the extent AdventureNLearn holds relicensing rights. Characters, artwork, models, story, lore, music, sound assets, creative content embedded in software, contributor-owned material and third-party assets are excluded and retain their existing rights and permissions. Previously granted MIT rights, upstream licenses, dependency notices and confidentiality safeguards remain unaffected.

## Handoff (for AI / new sessions)

Read **[HANDOFF.md](./HANDOFF.md)** before changing the game. It lists durable features, known gaps, verify commands, and publish rules. Sandbox sessions wipe uncommitted work — push early.
