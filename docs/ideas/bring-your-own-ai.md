# Idea: bring your own AI

Status: **idea, not decided.** Raised by Jim, 2026-12-21. Not an ADR and not scheduled. If it goes ahead, it becomes
an issue and probably an amendment to ADR-0030.

## The problem

People will want AI to help design and re-theme their events. The Composer already has AI help (ADR-0030), but it
runs on the service's own Anthropic key, so every request costs the service money. Camporee Conductor is unfunded
and lets anyone create and reuse event designs. It can pay for AI in small amounts, but not for everyone who might
use it.

## The idea

Let organizers use **their own AI** (Claude, ChatGPT, Gemini, whatever they pay for) instead of the service's.
Conductor gives them a ready-made prompt to take to their AI. Their AI then either:

- writes text or fields that come back into Conductor, or
- works with Conductor directly to change the design as they ask.

Example: an organizer re-themes last year's event and asks their AI to rewrite the story, the rules and the
Activity text to fit the new theme.

How to build it is open. Some directions, cheapest first:

1. **Copy a prompt, paste back an answer.** A "Use your own AI" button copies a prompt: the instructions, the
   Event or Activity as JSON (the cartridge shape, ADR-0012) and the JSON Schema it must fit. The organizer pastes
   it into any chatbot, then pastes the answer back. Conductor validates it and shows it as a proposal, as the
   hosted AI does today. Works with any provider, costs the service nothing, needs no keys.
2. **Download a design kit.** A zip of the design documents, the schemas and an instructions file, for an AI that
   works on files (Claude Code, Cowork, ChatGPT with uploads). The edited documents come back as an import.
3. **The organizer's own API key.** The Composer's AI buttons use a key the organizer supplies. Same features as
   now, their bill. Means holding other people's keys, which is a security job of its own.
4. **Conductor as a tool their AI can call** (an MCP server or a public API). Their AI reads and proposes changes
   to the design directly. The most "interoperating", and the most work.

## What any version would keep (from existing ADRs)

- **AI output is a proposal, never a save** (ADR-0030 item 3). A pasted or imported answer goes through the same
  schema check, the structural diff of allowed changes (ADR-0030 item 4) and a person's accept, with Undo.
- **No personal data in the prompt** (ADR-0030 item 5, ADR-0031 rule 4). The copied prompt carries the design
  only: never contacts, Officials or anything from a roster. This matters more here, since it goes to a provider
  the service doesn't choose.
- **The cartridge shape is the interface** (ADR-0012). The JSON the AI sees and returns is the same document the
  DB stores, so there's nothing to translate.
- **Never on the event-day path** (ADR-0010). Composer only.

## Open questions

- Hosted AI and bring-your-own side by side? For example, a small free allowance on the service's key, then your
  own AI after that.
- What may bring-your-own AI change? The same list as the hosted AI (text and field wording only), or more, such as
  adding fields or Activities, since the organizer is paying and reviewing?
- How much can a person paste? A whole Event with all its Activities may be too long for some chatbots; one
  Activity at a time may be the practical unit.
- Can the prompt itself be a Template-library item that organizers share and improve?
