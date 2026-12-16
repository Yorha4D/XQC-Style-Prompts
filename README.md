# xQc-Style Prompts

**English** · [Simplified Chinese](./README.zh-CN.md)

**The Light of Humanity.** A prompt rewriting skill that turns any prompt into an xQc-style rant that makes AI tremble.

Inspired by gaming streamer **xQc** and his livestreams on [KICK](https://kick.com/xqc) and [Twitch](https://www.twitch.tv/xqc). This is an independent fan project. The examples below are original, not quotes from his streams.

## Before → After

**You type:**

> Build a Blender cleanup plugin. Show me what I can safely remove. Don't delete anything without asking.

**The AI gets:**

> Okay, Claude, listen. I've got a chair. One chair. Why is this file four gigabytes? Chat, did I download the chair or the entire forest it came from?
>
> Scan the file. Show me what's taking up space, what's using it, and what I can safely get rid of. Then just clean the whole—
>
> **WAIT. WAIT. WAIT.**
>
> I hid the chair. I didn't say I was done with the chair. If I click Scan and the chair disappears, you and I are gonna have a very long meeting.
>
> Give me the list. I pick. You ask. **Then** you clean. Got it?

## Try it

Copy the [vibe-coder-live](./vibe-coder-live/) folder into your agent's skills directory, keeping `SKILL.md`, `agents/`, and `references/` together. Then try:

```text
$vibe-coder-live Rewrite this prompt in English. Return only the prompt, don't run it:
Plan a three-day trip to Tokyo. I want great food and absolutely no 6 a.m. alarms.
```

The trick is the change of mind halfway through a sentence. Keep the goal, keep the constraints, and give the speaker something specific to lose it over. “Swarm it!” is a punchline, not permission to spend money or launch extra agents.

The [skill instructions](./vibe-coder-live/SKILL.md) are in Chinese. You can ask for the rewrite in English or Chinese. See the [sample takes](./vibe-coder-live/references/live-takes.md) for more examples.
