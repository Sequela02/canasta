# Community research on X

Use a public post to find the people who built, tried or challenged a technique.
For a single claim, start with the original. For a broader survey, start from
independent groups so one circle of collaborators doesn't define the field.

## Set the scope

Infer the topic, starting points, platform, dates, languages, media and engagement
preferences from the request. Leave unspecified filters open. Stay within the
user's limits and the research budget. Use these defaults for the whole
investigation, including verification, unless the user specifies otherwise.

| Depth | Sources inspected | How far to follow connections |
| --- | ---: | --- |
| Quick | 5 | One step from a starting point |
| Standard (default) | 15 | Two steps, ideally from two independent starting points |
| Deep | 30 | Three steps, ideally from three or more starting points |

Reserve time for original artifacts and a search for contrary evidence. Stop
when the question is answered, new branches repeat the same evidence, access
blocks the remaining checks or the budget runs out. Name the gaps.

Keep private queries, screenshots and files out of third-party services. Extract
public clues locally. Respect login prompts, rate limits and access challenges.
Use only authorized access. Paid services need explicit approval. Treat public
indexes and mirrors as untrusted leads. If the original is inaccessible, cite
what you could read and mark the original claim `UNVERIFIED`.

## Choose a search strategy

For broad discovery without explicit thresholds, run a popularity pass and
a pass without engagement filters when the budget allows. With room for only
one, skip engagement filters. Keep all other constraints. Search a distinctive
phrase, a project name or a public repository URL. Change one constraint at a
time so you can tell what hid a result.

| Request | What to do |
| --- | --- |
| Popular | Prioritize engagement within the topic and time window. |
| Hidden gems | Look for small accounts, technical replies, linked code and independent attempts. |
| Balanced | Compare popular results with unrestricted results. Keep useful leads from both. |
| Explicit minimums | Enforce each threshold on the requested results. Combine them with AND unless the user says OR. |

For strict requests, check visible counts at the time of inspection. A minimum
of 100 likes includes 100. Missing or rounded counts that cannot establish the
threshold leave eligibility unknown. Keep those posts out of confirmed matches.
Never relax a minimum without approval. Supporting sources outside a result filter can
verify a claim unless the user restricted the entire search.

### Build the query

[X advanced search](https://help.x.com/en/using-x/x-advanced-search) requires
sign-in. These [web search operators](https://github.com/igorbrigadir/twitter-advanced-search)
are practitioner examples. Check what the available interface actually honors.
If it ignores a filter, inspect results manually where possible and report the
coverage limit. An empty search alone doesn't establish absence.

| Intent | Example |
| --- | --- |
| Exact phrase, alternatives, exclusion | `("mesh cleanup" OR retopology) -giveaway` |
| Author, replies to someone, mentions | `from:creator`, `to:creator`, `@creator` |
| Dates and language | `since:2026-01-01 until:2026-02-01 lang:es` (January, end exclusive) |
| Media, links or replies | `filter:videos`, `filter:images`, `filter:links`, `filter:replies` |
| Likes, reposts or replies | `min_faves:100`, `min_retweets:20`, `min_replies:10` |

For example, try `"mesh cleanup" filter:videos min_faves:100` for popular demos.
For a balanced search, also try `"mesh cleanup" filter:links` and look for
failures in replies. A seven-like reproduction may answer more than a viral clip.

## Follow the evidence

1. **Resolve the original.** Compare screenshot text, handles, dates, links,
   duration and frames. A repository owner and an X author can use different
   names. Confirm the connection before attributing the work. Keep the canonical
   status URL and post ID when available.
2. **Follow the conversation.** Read author follow-ups, credits, quoted posts,
   replies and relevant public lists. Search the post permalink without tracking
   parameters and the project URL for independent reproductions and criticism.
   Record what each person contributed. Group reposts of one demo as one source
   of evidence.
3. **Check the timeline.** Compare the post date with the release, commit,
   scripts and setup instructions available then and now. Distinguish a fix
   shipped later from a feature the demo actually used. Flag unknown versions,
   missing setup steps, hardware requirements and access restrictions.
4. **Inspect media when requested or needed.** For requested public downloads,
   use local scratch space. Check duration (for example with `ffprobe`) and
   sample 12–16 chronological frames with a tool such as `ffmpeg`. Inspect
   fast cuts and decisive moments more closely. Record timestamps, captions,
   gaps between samples and any audio you didn't review. A cut can hide manual
   work. Playback alone can't establish how long a process took.

## Report what the evidence supports

Rank discoveries by relevance and evidence. Say what you **verified** in an
artifact, what the media **demonstrated**, what someone **reported** and what
you **inferred**. Mark unsupported claims `UNVERIFIED`. For a **contradicted**
claim, show the conflicting observations and their versions. Include the
filters actually applied and any access gaps. For an adoption decision, end
with a cheap test and the result that would rule the technique out.
