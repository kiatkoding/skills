# Promotion kit

A course's promotion kit is what its Instagram carousel teaches before it mentions the course, the pictures on those slides, and the captions for Instagram, WhatsApp, LinkedIn and Threads. The admin's Promosi tab draws the carousel (1080 × 1350) and a poster (4:5, 1:1 or 9:16) from the kit and from the live course: its title, cover, curriculum and price. The creator picks one of twelve looks and downloads the PNGs there. You never make the PNGs.

The kit belongs to the course itself, live or not. It is not part of the course's content versions, so `update_promo_kit` saves at once, and a draft version's id leads to its live course.

## Tools

- `get_promo_kit`: the saved kit, or `content: null` when there is none yet. Read it first, and keep what the creator wrote unless they ask for a rewrite.
- `update_promo_kit`: send only what changes. `knowledge` replaces every teaching slide, `captions` replaces the channels it names, and `bridge` and `course_image` replace theirs. A course without a kit needs `knowledge`, `bridge` and all four captions in the first call.
- `create_promo_image_upload`: a curl command with a one-hour token. Run it once per picture. The answer's `path` goes into a slide's `image` or into `course_image`.

Everything is checked before anything is saved, and every problem comes back at once. Fix them all and send again.

## The carousel

The carousel teaches before it sells. It has 3 to 7 teaching slides, then the course slides the admin adds from the course itself: the course with its picture and your `bridge` sentence, its curriculum, and the price with a QR code.

| kind | Fields | Limits |
|---|---|---|
| `hook` | `title`, `subtitle` | first slide only; title 90, subtitle 160 characters |
| `concept` | `title`, `body`, `image` | title 70, body 320 |
| `compare` | `title`, `left` and `right` (`name`, `items`), `image` | name 28, 2 to 5 items of 70 |
| `flow` | `title`, `steps`, `loops`, `caption`, `image` | 3 to 6 steps of 48, caption 160 |
| `points` | `title`, `items`, `image` | 2 to 5 items of 110 |

- Open with a hook: a question or a claim about the topic that a learner would stop scrolling for.
- Then teach one idea per slide, from the course's own material. Use `compare` for two approaches side by side, and `flow` for steps in order. Set `loops` on a flow whose last step leads back to the first, such as an agent loop.
- `bridge`, up to 200 characters, turns from the topic to the course on the course slide.

## Pictures

- Every kind but the hook takes an optional `image`, drawn under the title in the space the words leave, never cropped. Use a real screenshot from the course or an illustration that shows the slide's idea.
- Put pictures only on light slides: a concept, at most 4 points or 4 flow steps, at most 4 lines per compare column. The server refuses a picture on a fuller slide, since it would shrink to a strip.
- `course_image` replaces the course's cover on the course slide and the poster. Set it to `null` to go back to the cover.
- Pictures come only from `create_promo_image_upload`. Crop screenshots to what matters, and never show tokens, keys, passwords or anyone's private data.

## Captions

- Instagram: up to 2200 characters, ending with 3 to 6 hashtags. Links in Instagram captions cannot be clicked, so write "Link di bio." instead.
- WhatsApp (up to 1000), LinkedIn (up to 3000) and Threads (up to 500): write `{link}` where the course link goes. The admin replaces it with the course link and UTM tags when the creator copies the caption.
- Hashtags, lowercase, on the last line: 3 to 5 on LinkedIn, exactly one on Threads (Threads shows it as the post's topic), none on WhatsApp.
- Emoji: none on the slides, at most two in the Instagram and WhatsApp captions, and at most one in LinkedIn and Threads.

## Writing rules

The kit is held to the same rules as the admin's AI writer, for every part you send:

- No em dashes, no hype or filler words, no slogans. Follow [writing.md](writing.md).
- No number above ten that is not in the course info, its curriculum or its public lessons. Never invent learner counts, ratings, testimonials, results or features.
- Write in Indonesian unless the creator asks otherwise, and address the reader as "kamu".
