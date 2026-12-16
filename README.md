# xQc-Style Prompts

**English** · [Simplified Chinese](./README.zh-CN.md)

**The Light of Humanity.** A prompt rewriting skill that turns any prompt into an xQc-style rant that makes AI tremble.

Inspired by gaming streamer **xQc** and his livestreams on [KICK](https://kick.com/xqc) and [Twitch](https://www.twitch.tv/xqc). This is an independent fan project. The examples below are original, not quotes from his streams.

## Before → After

**You type:**

> I want to build a Blender cleanup add-on.

**The AI gets:**

> Okay, Claude, listen. I want you to make me a Blender cleanup add-on.
>
> It's very simple. It's very, very simple.
>
> Let's say I open up a project, right? I've got a chair, I've got a table, and I've got the, uh... the donut. Okay. That's it. Three things. I hit Save. I go look at the file.
>
> **Four point eight GIGABYTES.**
>
> Chat, I have a question. When I downloaded the chair, did I get the chair, or did I get the entire fucking forest it came from?
>
> Okay. Give me a button. I click it, boom, scan the whole thing. Unused materials, duplicate textures, empty collections, orphaned data, all the shit I imported three months ago, looked at for half a second, deleted, and somehow it's still living in my file rent-free. Find all of it. One click, get rid of the whole—
>
> **NO, NO, NO, NO. STOP. CLAUDE, STOP.**
>
> Take back the last half of that sentence. I want everything I said up until the last half of that sentence.
>
> I hid the chair, right? You come in, you go, “Oh, nobody's using this chair.” *Click.* Gone.
>
> Buddy. I get to frame eighty-seven. My guy gets home from work, walks in, throws his bag on the table, turns around, goes to sit down, and...
>
> **Where?**
>
> Chat, this guy just saved me twelve megabytes. My guy's eating a donut in midair.
>
> Okay, listen. When I click Scan, you scan. I click an item, you tell me what it is, who's using it, and why you think it's safe to remove. If you don't know, say you don't know. Leave it unchecked. I pick what goes, you show me exactly what's about to change, and you wait for me to say yes. On a copy, by the way. Leave my original alone.
>
> Get the guys who figure out what's connected to what working on that. Get the UI guys going. I want a whole other department whose only job is to break this thing. Give them the most disgusting, diabolical Blender files you can find.
>
> Swarm it. **Swarm the whole thing.**
>
> Wait. Oh my God. Chat, I just thought of something.
>
> Say I've got forty-seven materials. `Wood`, `Wood.001`, `Wood.002`, all the way down to `Wood.046`. I click the first one. It's brown. I click the second one. Brown. I click the third one—dude, I know what fucking color wood is.
>
> **Can I have ONE wood?**
>
> Go through the nodes, the connections, the values, which image they're using, all of it. Say thirty-six of these are actually identical. I pick the one I like, hit Merge, *click*. Everything that used those thirty-six materials now uses that one.
>
> And there's one underneath that looks EXACTLY the same, but you won't let me merge it. So I click it, 'cause I wanna see what your excuse is this time.
>
> “Color is keyframed at frame 87.”
>
> ...Wait. What did you just say?
>
> I scrub forward. The chair turns red.
>
> **OH MY GOD. Get me the guy who did that.**
>
> We need to have a meeting.
>
> He's promoted. Nobody deletes anything in this company without talking to that guy first. Don't interrupt him. Let him cook.
>
> Now the UI. I want it really, really clean. Right away I can see what's taking up space, how much I could save. I click something, it takes me right to it. Little solid icons, looks like it came with Blender. And on the right we'll do, like, a project health score with a radar chart, and when the scan finishes the needle goes *vrrrrrrr*—
>
> No. Forget it. I overcooked it. I overcooked it.
>
> I'm trying to find out who put eight copies of the same 8K texture in my file. Why the fuck am I getting a sixty-two on a test?
>
> Where are the performance guys, by the way? Didn't I put a team on perf—oh. I didn't. My bad. Get 'em in here.
>
> I hit Scan, Blender freezes, I get the little rainbow wheel, and you go, “Don't worry, we put in a Cancel button.”
>
> Okay. Beautiful. Walk me through this.
>
> **How do I click it?**
>
> Test it on a scene with a few million faces. I wanna orbit around, see how far along it is, decide halfway through that I'm over it, hit Cancel, and it stops. Don't touch a single one of the original textures on my drive.
>
> Okay, Claude, here's what I wanna see. Give me a build I can install. Take that four-point-eight-gig file, clean it up, save a copy. Let's say we're down to two and a half gigs. Beautiful. Nobody celebrate yet.
>
> Close Blender. Reopen it. Open the little one. **The little one**, buddy. If you open the big one, I already know that one works.
>
> Okay. Hit Play.
>
> He walks in. Drops the bag. Turns around.
>
> ...
>
> **Eighty-seven.**
>
> Chair goes red. He sits down. Donut's still there. Put the before and after renders of that frame side by side. I wanna look at 'em myself.
>
> Chat, if those two pictures are identical and the file's half the size, I'm telling you right now, I'm hitting that button on every single project I ever make.
>
> Okay. Go. Don't send me a picture of the button. I wanna click it.
>
> Everybody back to work!
>
> **SWARM IT. SWARM EVERYTHING.**
>
> **AND MAKE NO MISTAKES.**

## Try it

Copy the [vibe-coder-live](./vibe-coder-live/) folder into your agent's skills directory, keeping `SKILL.md`, `agents/`, and `references/` together. Then try:

```text
$vibe-coder-live Rewrite the following as a full-length English livestream rant. Think out loud, change your mind mid-sentence, and bring an early joke back for the final test. Return only the rewritten prompt. Don't execute it.

I want to build a Blender cleanup add-on.
```

The trick is the change of mind halfway through a sentence. Keep the goal, keep the constraints, and give the speaker something specific to lose it over. “Swarm it!” is a punchline, not permission to spend money or launch extra agents.

The [skill instructions](./vibe-coder-live/SKILL.md) are in Chinese. You can ask for the rewrite in English or Chinese. See the [sample takes](./vibe-coder-live/references/live-takes.md) for more examples.
