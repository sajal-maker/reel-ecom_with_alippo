---
name: alippo-reels-context
description: Full working context for the Alippo animated Instagram reel series ("Her AI Co-founder", page ecom_with_alippo): what has been made, the rules every script must pass, how scripts are tested, and how a reel is produced with Blender and ElevenLabs. Use this whenever the work touches Alippo reels in any way: a new reel topic, a script, a first line, a caption, a cover, a podcast episode, the founder judges, research for the page, or continuing production. Read it before writing a single line, even if the request looks small.
---

# Alippo reels: context and method

State as of 27 Nov 2026. Everything here was agreed with the page owner over about a week of work. Where this file and `references/script-rules.md` disagree, the rules page wins, because it is updated the same day the owner corrects something.

## 1. The project

- **Page:** instagram.com/ecom_with_alippo, called "Her AI Co-founder". New page, organic growth only. A 10-day growth push started on 24 Nov 2026.
- **Product:** Alippo, an AI co-founder that builds and runs an online store on Alippo's own platform. It watches the store, prepares a fix, and nothing goes live without the owner's yes.
- **Audience:** people in India who already run an e-commerce business, including sellers who take orders in Instagram DMs. Not beginners.
- **Reference page:** instagram.com/canwebuildthis (an animated girl with AI mascots; several show formats; she speaks first; punchline endings). Notes in `references/research/demand-and-reference-page.md`.
- **Your role:** act as the page's social media manager. Give a decisive do or stop call first, caveats after. Push back bluntly, including on your own drafts.

## 2. The two characters (frozen)

- **Alippo, the mascot:** male, always calm, dry. No laughing, no crying, no raised voice. He states; he does not interview her. He never says what he cannot do.
- **The owner:** a young woman who sells jewellery online. She carries the feeling, toned down. She decides; Alippo takes the work that is not a founder's job.
- The look and the two voices were frozen after the first reel. Only scripts and the weather behind the window change. Any new look or set needs one still image approved before any video.

## 3. What has been made

Finished videos (in the project folder):

| Video | Format |
|---|---|
| order-will-come-back (versions A and B) | First reel, "Alippo did it" story |
| gta-6-got-paid-first | News-hook reel |
| chatgpt-named-3-shops-not-yours | Term reel (AEO) |
| wait-dont-go-exit-intent | Story reel |
| you-lost-1-lakh-this-diwali | Story reel |
| podcast-ep1-ads-eating-the-margin | Podcast episode 1 (the owner's 10 out of 10; the template) |
| podcast-ep2-three-lakh-in-wishlists | Podcast episode 2, with cover and caption |
| podcast-ep3-sixty-thousand-in-carts | Podcast episode 3, with cover and caption |

Which of these are posted is not recorded here; ask the owner.

Scripts in progress: `reel-instagram-shut-my-page` (why an Instagram seller needs a website; draft 4, not yet approved; two earlier versions were rejected by the owner even though the founder judges scored them 6.1 to 6.6, so judge scores do not predict the owner's verdict). Drafts of podcast episodes 4 to 8 exist but were written before the founder judges; treat them as raw material.

Podcast set (approved look): two cream sofas (his larger), black headphones, floor-stand microphones, rain outside with no sound, white light on the two of them and a dark background. A whiteboard appears when Alippo shows figures.

## 4. How a script is made

Read `references/script-rules.md` first, every time, and report against its check table in every script reply. The short version:

1. **Topic from real demand.** Pick from what owners say hurts (`references/research/owner-pain-points-nov-2026.md`), in the owner's words, not the marketer's term. Name which demand bucket the topic sits in.
2. **Problem and fix from the approved list.** `references/approved-problems-and-solutions.md` holds the team's 15 approved pairs (from their "AIC Script" sheet; check the live sheet for new rows). Never invent a problem. The fix is something Alippo already changed on her store, with her approval, and with no downside.
3. **Alippo can really do it.** Check `references/what-alippo-can-and-cannot-do.md`. It does not run ads, post on Instagram, work on Shopify or sell on marketplaces.
4. **First lines before bodies.** Send three first lines, each rated 9 or more by you, and let the owner pick. The first line is a money or loss verdict about her own shop in about ten words, with one meaning only. Test: "why would anyone stop on this?"
5. **Full script.** Shown in the chat and saved to a file. Plain words a person who never ran a shop can follow. Each line answers the line before it. Problem, cause, fact and fix are one chain; a true fact that does not support the cause is cut.
6. **It must make the viewer feel something.** Name the one feeling before writing. The hook comes first; the feeling comes in the second half, carried by one physical, personal detail (the corner of returned parcels, the thank-you note nobody read).
7. **Three questions before production:** who sends it to whom, what is worth saving, which line earns the like.

Templates to copy for shape, length and tone:
- Short reel: `references/scripts/rto-down-by-28.txt` (10 lines, about 85 words).
- Podcast episode: `references/scripts/ep1-ads-eating-the-margin.txt` (15 lines, about 138 words). Do not redesign it from reader scores.

Podcast rules worth remembering: she opens with her loss line; Alippo says the fix in words and the board only supports it; a board holds three things at most, and more is split into boards shown one after another; the result gets its own board; a figure for the example store carries an "example store" tag; each episode ends on a question the next one answers.

## 5. How a script is checked

1. **Rate it yourself first**, with weak points and the fix applied, before the owner asks. Your ratings run one to two points above the owner's; say what their score would likely be.
2. **Layman reader:** one fresh reader with no tools who has never run a shop. Ask what they felt at each line, what they did not understand, which lines do not connect, and one word for the end.
3. **Nine founder judges:** three fresh readers with no tools, three personas each, eight questions (stop on line one, swipe point, untrue or ad-like lines, convinced or not, share, save, the like line, score and approve). Personas and every round so far are in `references/founder-judges.md`.
4. **Report the tally honestly.** These judges top out near 7 without a real store result; "all nine approve" is not a reachable gate. Stop after two or three rounds. Do not rewrite lines the owner dictated because of judge scores without asking.

What the judges punish every time: three statistics spoken in a row; survey data from another country on an Indian store; a result with no real store behind it; any line where the mascot lists what he does; a first line that is good news with no tension.

## 6. How a reel is produced

Voice and video are made only after the owner's go-ahead for that reel.

1. **Voice (ElevenLabs).** Voices: Will for Alippo, Laura for the owner; model eleven_v4. Lines live in `make_voices.py` as a block per reel. Each line is recorded, transcribed back and compared with the script; a line that is heard wrong is re-recorded. The lines are then joined into one track with fixed gaps.
   - The API key lives in `.env.local`. Never open, print or paste it, and never ask for a key in chat. Load it only with `set -a && . ./.env.local && set +a` and mask the output.
2. **Timing.** `blender/timeline.py` holds each line's speaker, shots, caption chunks and cut times. Cuts follow the measured pauses in the voice.
3. **Animation (Blender 4.5, EEVEE, headless).** `blender/podcast.py` builds the set, poses, lip movement, moods and the whiteboard faces from the timeline. Render a contact sheet of test stills first, and look at it, before the full render (about three seconds a frame).
4. **Captions and tags.** `blender/captions.py` draws the burned-in captions, the "example store" tag and any title card.
5. **Encode.** `blender/pipeline_podcast.sh <episode id> <output name>` renders, captions and joins the voice track. Finished frames are skipped on a re-run.
6. **Check the result:** frame count, duration, a sheet of finished frames. You cannot hear the video; say so and ask the owner to watch once with sound.
7. **Cover.** `blender/cover_dramatic.py` puts a three-part title on a still: a short top line, the rupee figure very large, a red bar. Keep the top line short.
8. **Caption.** Opens on the loss, then a numbered, save-worthy list with sources named, one honest limit, then "Alippo automates it for you", then 15 comma-separated keywords. No hashtags. Under 2,200 characters.

## 7. Research so far

- `references/research/owner-pain-points-nov-2026.md`: owners' own posts, ranked. Top: refused cash-on-delivery parcels; visitors who do not buy; courier disputes; falling Instagram reach; trust in an unknown website; one person doing everything; unknown real profit.
- `references/research/cart-and-checkout-facts.md`: why carts are left, figures checked at the source.
- `references/research/demand-and-reference-page.md`: what Indian e-commerce viewers watch, and how the reference page writes.
- `references/research/top-reels-ecommerce-automation-for-owners.md`: the most-liked reels on automation for store owners.

## 8. How the owner wants the work done

- Change only what was asked. Show full scripts in the chat and save them.
- Plain, layman words. No one-line ideas in place of a script.
- Report real scores and real failures. Never present an example figure as a real result.
- In discussion or brainstorm mode, no call to action at the end of a reply.
- Captions say "Alippo automates it for you", never "does it".
- Scripts are built on doubts people already have, not on feature demos.

## 9. Open questions (27 Nov 2026)

- A real store's before-and-after result, to replace example figures.
- Whether guest checkout keeps the phone check for cash-on-delivery orders.
- Whether Alippo can send one WhatsApp to all past customers at once.
- The owner's research CSV has not been read (the app could not open their Desktop folder).

## 10. Files in this skill

- `references/script-rules.md`: the rules page. Read first.
- `references/approved-problems-and-solutions.md`: the 15 approved pairs.
- `references/what-alippo-can-and-cannot-do.md`: features and limits, from Alippo's blog.
- `references/founder-judges.md`: the nine personas and what they said in every round.
- `references/scripts/`: the two locked templates, episodes 2 and 3, and their captions.
- `references/research/`: the four research files above.
