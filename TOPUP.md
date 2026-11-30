# Daily Buffer top-up (Zero to Investor)

Buffer's free plan holds at most 10 scheduled posts per channel. `posts.json` lists every planned post
(full episodes and Shorts on YouTube, course clips on TikTok). Once a day, keep each channel's queue filled:

1. Buffer `get_account` -> organization "My Organization" (`672ccbcb2d5181cba9868216`) and `currentTime`.
2. Buffer `list_posts` for that organization, statuses scheduled, sending, sent and error, `first` 100
   (page through with `after`). A planned post counts as done when a Buffer post on the same channel has
   the same video URL (assets[].source) as the plan's `video_url`.
3. Go through `posts.json` posts in order of `dueAt`. Skip posts that are done and posts whose `dueAt` is
   less than 30 minutes after `currentTime`. For each remaining post, if its channel has fewer than
   9 scheduled posts (keep 1 slot free for the nightly market short), create it:
   - `schedulingType` "automatic", `mode` "customScheduled", `dueAt` from the plan, `text` from the plan,
     `assets` [{"video": {"url": video_url, "metadata": {"title": <title>, "thumbnailOffset": 1500}}}]
   - YouTube: `metadata.youtube` = {type, title from the plan, categoryId "27", privacy "public",
     madeForKids false, isAiGenerated true, notifySubscribers true}
   - TikTok: `metadata.tiktok` = {title from the plan, isAiGenerated true}
4. A post that a channel cannot take yet is created on a later day. Never create a post twice, never
   change or delete existing posts, and never post anything that is not in `posts.json`.
5. Report in one or two lines what was added and anything with status error.


Instagram is no longer used (Stijn stopped it on 30 Nov 2026): never create Instagram posts, even if an Instagram channel is still connected in Buffer.

YouTube on Buffer's free plan allows only 2 posts per 24 hours, so YouTube gets only the full episodes (every 2 days at 12:00) plus the nightly recap. Never create YouTube clip Shorts. Schedule every post at exactly the dueAt in posts.json.
