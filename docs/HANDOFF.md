# HANDOFF — Vet24 after-hours assistant (2026-12-09)

Read in this order:
1. `CLAUDE.md` in this repo.
2. This file.
3. The **plan doc**. It is the source of truth: read the sections you need before you answer anything about Vet24.
4. `~/Escritorio/LambdaWorks/vet24-whatsapp/CLAUDE.md` and `docs/relevamiento.md`, for the WhatsApp work.

The Hub MCP **token expired** (HTTP 401). The user has to regenerate it in the Hub settings before `get_context`, deploys or logs will work.

## The user and how to work with them
- LambdaWorks dev in Rosario. Reply in **rioplatense Spanish**, short. Ask one question at a time, then stop.
- **Read the plan before you answer.** The user is tired of re-explaining. Record every answer or decision they give (in chat or in a file) **in the plan, in the same turn**. Memory: `feedback-read-plan-first`.
- **Ask before every commit or push.** Conventional commits **in Spanish**, with **no Co-Authored-By or AI attribution**.
- **Secrets never go through chat.** The user loads them (Hub UI, `.env` files). An exception the user accepted: the throwaway Faxtel SIP password was shared on purpose.
- **VPS:** the user runs the commands and pastes the output. User `lambdaworks`, no sudo.

## The project
Vet24 is a vet clinic in Rosario with two sites:
- **Mendoza 1960:** 24 h every day, including holidays. Urgencias.
- **9 de Julio 1264:** all specialists. Monday to Friday 9–20:30, Saturday 9–12:30, closed on holidays.

Two channels:
1. **Phone, 21–09 and holidays:** the clinic's ZYCOO **CooVox-T100** (operated by **Faxtel**, contact **Pablo**) sends calls by SIP to an **ElevenLabs** agent.
2. **WhatsApp, 24 h:** a new bot that **replaces the current one** on the same number. Repo `vet24-whatsapp`.

The clinic system is **Mercurio**, which we don't own. All clinic data is read and written through Mercurio's API, and we keep no copy of it.

## Decisions (do not re-litigate)
| Date | Decision |
| --- | --- |
| 2026-12-04 | The T100 trunk to ElevenLabs **authenticates by IP, without registration**. ElevenLabs rejects SIP REGISTER: with Authentication on, the T100 marked the trunk "Rejected" and never used it. |
| 2026-12-04 | The clinic's T100 is configured **by Pablo (Faxtel) with the user present**, copying the setup that worked at Faxtel. |
| 2026-12-02 | The agent **never suggests a specialty**. The first visit is always clinical; a clinical vet refers to specialists. No doses, drugs, diagnoses or medical opinions. |
| 2026-12-02 | Vet24's **4-level triage** (red, orange, yellow, green) is the urgency flow. On WhatsApp it uses buttons, never the LLM. |
| 2026-11-27 | The WhatsApp bot replaces the current one **24 h a day**. One backend with a `ClinicData` port serves both WhatsApp and the voice agent's server tools. When Mercurio's docs arrive, only the Mercurio adapter's mapper changes. |
| 2026-11-25 | **The production ElevenLabs account belongs to Vet24** (their email, card and spend limit). LambdaWorks operates it. |
| 2026-11-25 | **No transfer at night.** Urgencias are told to go to Mendoza 1960 and the call ends. |
| 2026-11-20 | Voice provider: **ElevenLabs Agents** (lab median 1070 ms vs about 2000 ms for OpenAI Realtime). |
| 2026-11-20 | WhatsApp: deterministic buttons; a cheap LLM only for free text, with caps. Urgencias never go through the LLM. |
| 2026-11-06 | The SIP lab runs by hand on the shared Hub VPS (72.61.50.55). |

## Where everything lives
| What | Where |
| --- | --- |
| **Plan doc** | https://claude.ai/artifact/Tun2eGWMZvvg4CBmNFg28t. Doc id `d9ec07e8-4110-4b9d-a828-dfd89b66b105`, body node `af140579-0e4b`, rev 97. Read and edit it with the Claude Docs tools only. |
| Plan: Vet24 answers | Table `mm0ypg7f03w.59267`, plus the "Otras respuestas" block, the triage table and the triage texts below it. |
| Plan: Faxtel answers and test result | Table `mm0ypg7f03w.67616`, and the "Prueba en Faxtel (4/12)" block after the window steps. |
| Client documents | `~/Descargas/RESPUESTAS VET24 BOT.docx`, `~/Descargas/BOT_TRIAGE_VETERINARIO_VET24.docx`. Both are already summarized in the plan. |
| Faxtel questions sent | `docs/preguntas-faxtel.pdf` (untracked). |
| Local memory | `~/.claude/projects/-home-bussa-Escritorio-LambdaWorks-vet24-sip-lab/memory/` |

## State: phone (this repo)

### ElevenLabs accounts (messy, read carefully)
- **Old account (LambdaWorks lab):** **out of credit since 2026-12-02.**
  - Lab agent `agent_3701m7mnre5xfz79qj609ey0vr2p`, which still has a **stale workflow** that transfers urgencias.
  - Lab number `+5493410000099`.
  - Orphan test number `+5493410000098` (`phnum_9201m8vwvg0gfqqa7sgfd2jjqfyx`). **Delete it.**
- **New account (key from "another account", owner not recorded):** plan starter, about 21,500 of 40,000 credits left on 2026-12-04. The key is in `elevenlabs/.env` as `ELEVENLABS_API_KEY`.
  - Agent `agent_4501m8vycvy5e4dtnqmrx014504y`, "Vet24 Lab - Fuera de horario". It has the current prompt and no workflow. Voice Melanie, `bN1bDXgDIGX5lw0rtY2B`. LLM `deepseek-v41-flash`.
  - Test number `+5493410000097` (`phnum_7201m8vydevyeg0r1e0efp9g67g3`). It accepts calls **only from 190.111.115.210** (Faxtel's public IP), with no credentials. `elevenlabs/phone_number_faxtel.json` mirrors it.
  - That key **gets 403 on `sip-messages`**, so SIP traces can't be read with it. Use `/v1/convai/conversations` instead: the transcripts and termination reasons are there.
- **Repo vs accounts:** `elevenlabs/agents.json` still points to the **old** agent, and the agent config still has the stale `workflow`.
  - **Do not run `scripts/elevenlabs.sh push`** until this is fixed.
  - The CLI may read the new key from `elevenlabs/.env`, so it could hit the wrong account.
  - Fix plan: remove `workflow` from the config, then point `agents.json` at the account that will be kept.
- **Production:** a separate account owned by Vet24 (2026-11-25 decision). It isn't created yet and depends on Vet24 question 21.

### Agent behaviour (commits `a28f080`, `0509365` on `main`)
- **Prompt:** triage with fixed texts, a turno request (DNI, phone, pet, reason, preferred days), change, cancel and complaint requests, and sede and study information.
- **Hang-up:** it ends the call when it says goodbye, and `end_call` has `interruption_mode=disable_during_tool_and_turn`.
- **Known issue:** with `deepseek-v41-flash` it still doesn't call `end_call` after a bare goodbye such as "me equivoqué de número". It does hang up after urgencias and turno requests. Options: give the `end_call` tool a description (it has none), or try a stronger LLM and measure latency first.
- **Open decision, recorded in the plan:** should the agent hang up, or let the caller hang up?
- **Expressive tags:** the agent emits tags like "[warm]" and "[slow]" in its replies. Confirm they aren't spoken.

### T100 setup that worked at Faxtel (2026-12-04)
A cellphone called Faxtel's line (Net2phone). The call went through the Time Condition and reached the agent, with two-way audio.
- **Trunk "vet24":**
  - Basic: Client Mode, server `sip.rtc.elevenlabs.io`, port **5060**, **Authentication off**. "Unregistered" is the normal status.
  - Other: transport **UDP**, NAT Support on, SRTP off.
  - TLS on 5061 was never tested.
- **Outbound Control > Dial Rules:** pattern `5493410000097` → trunk vet24, with no `+`. The rule must be **first in the Dial Permission** the extension uses.
- **Night routing:**
  - Inbound Routes: the Net2phone route goes to the **Time Condition**. It used to go straight to the IVR.
  - Time Conditions: Non-business hours → Trunk vet24, Number `5493410000097`.
  - Holidays field exists in the Time Condition. Load national holidays.
- **Hang-up:** when the agent calls `end_call`, the T100 hangs up correctly.
- **Still pending:**
  - No failover: if ElevenLabs doesn't answer, the call dies.
  - The T100 recorded nothing. Call Recording on the trunk was "Disabled", then set to In & Out, and still nothing. Suspect missing storage, or that the recording belongs to the Net2phone trunk.
- **At the clinic, the same plus:**
  - The clinic's public IP. Is it static? IP auth depends on it.
  - A production number in Vet24's ElevenLabs account.
  - Change the clinic's Inbound Route to the Time Condition.
  - Clinic firmware version and line provider.

### Recordings
The user has audio recordings from the Faxtel visit. Ask them to drop the files in `recordings/`, then measure latency with `scripts/lab.sh latency`. That script needs separate tracks (`*-agent.wav16` and `*-caller.wav16`); if the files are mixed, a different method is needed. The target is median ≤ 1.4 s and p95 ≤ 2 s. The Rosario → ElevenLabs leg is still unmeasured.

### Git
- `main` is pushed.
- `develop` is behind `main`. It sits at `de6b67d`. CLAUDE.md says to keep `develop` equal to `main`, but `develop` deploys the old OpenAI webhook to Hub development. Ask the user before you push it.
- `.atl/` and `docs/preguntas-faxtel.pdf` are untracked and were never committed.
- The VPS Asterisk should be stopped when nobody is testing.

## State: WhatsApp (`~/Escritorio/LambdaWorks/vet24-whatsapp`)
- **Built 2026-11-27** (NestJS API + Next.js web, pnpm, Prisma):
  - Deterministic menu.
  - Urgencias text.
  - Booking flow against a **fake `ClinicData`**.
  - A **Mercurio adapter** whose guesses all live in `adapters/mercurio/mercurio.mapper.ts`.
  - Contract tests.
  - Human handoff plus an admin web inbox.
  - National holidays (movable ones still TODO).
  - **ElevenLabs server tools** at `POST /voice/tools/<name>`, with the `x-voice-tools-secret` header and a 2.5 s timeout.
- **Never deployed.**
  - Every GitHub Actions deploy run (`main` and `develop`) ended in **`startup_failure`** after 0 s, on 2026-11-27. Debug the workflow first: `gh run view <id>`, and check the repo secrets `HUB_PROJECT_ID` and `DEPLOY_WEBHOOK_SECRET`.
  - `https://dev.vet24.api.lambdaworks.ar` serves this repo's OpenAI webhook, not the WhatsApp API: `/whatsapp/webhook` returns 404.
  - In that repo, pushing `develop` deploys development and pushing `main` deploys **production**.
- **The voice agent doesn't use the server tools yet.** Its only tool is `end_call`. Target flow: agent → our backend (deployed by the Hub, never by hand) → `ClinicData` → Mercurio's booking API.
- **Out of date with the 2026-12-02 answers.** Next work, unblocked, and the user agreed it is the next step:
  1. **Urgencias:** the triage with yes/no buttons and the fixed texts from the plan. Name Mendoza 1960.
  2. **Turno:**
     - Ask for the DNI first. A first-time client needs full registration (fields are in the plan, Vet24 question 7).
     - The first visit is always clinical, and the bot never suggests specialists.
     - When no agenda is open, take DNI, phone, preferred date and time range, and specialty as a pending request.
  3. **New `ClinicData` operations:** change and cancel appointments, create a client and pet, and prices by category. Add them to the port, the fake adapter and the Mercurio mapper (as guesses), each with contract tests.
  4. **Information:**
     - Study requirements, payment methods (10 % cash discount), lab results on Geblix, and services per site.
     - Specialties with their professionals.
     - Home visits through Movet (form, or 3417776540, Monday to Friday 9–21).
     - Surgery quotes at 3415215105.
  5. **Human handoff:** only Monday to Friday 9–20:30, when people answer WhatsApp. Outside those hours, save it as a request for admin. Admin and billing complaints always go to a person.
  6. **Hours:** close open question 5 in `relevamiento.md`. 9 de Julio is Monday to Friday 9–20:30 and Saturday 9–12:30.
  7. Update `docs/relevamiento.md`.

## External blockers
1. **Mercurio:**
   - API docs, credentials and a test environment. This blocks real booking on both channels.
   - Where "pending tasks for admin" should land.
   - Whether the API can create clients, change appointments and cancel them.
2. **Vet24:**
   - Who operates the current WhatsApp bot, and how to migrate the number (questions 15 and 16).
   - Consent for an AI provider abroad, under Ley 25.326 (question 17).
   - The production ElevenLabs account (question 21).
   - Approval of the triage texts, whether alerts go to the night team, professionals' schedules, the price list, the virtual-assistant and recording notice (question 18), and the voice (question 19).
3. **Client report:** the switch from Twilio to SIP directo plus new costs. It was the week-2 deliverable.

## Prompt to paste in the new session
> Leé `docs/HANDOFF.md` y `CLAUDE.md` de `vet24-sip-lab`, después el plan (solo las secciones que necesites) y `CLAUDE.md` y `docs/relevamiento.md` de `vet24-whatsapp`. Seguimos con el bot de WhatsApp: actualizalo con las respuestas de Vet24 del 2/12 (triage con botones, turno con DNI y alta de cliente, cambiar y cancelar turno, información nueva, pase a humano de lunes a viernes de 9 a 20:30), sumando las operaciones nuevas a `ClinicData` con su adaptador falso, el mapper de Mercurio y tests de contrato. Antes de tocar código mostrame el plan de cambios. Aparte, averiguá por qué falla el deploy del repo (`startup_failure`).
