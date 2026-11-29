# Nine seconds before the deadline

[![make.fun](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/Sakti69/make-fun-nine-seconds-01/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/Sakti69/make-fun-nine-seconds-01/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)

A short video for the [make.fun bounty "Nine seconds before the deadline"](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600): the last ten seconds before a contest closes, as entries land and the leaderboard locks. A giant countdown ticks 10 to 0 while entries arrive in a live feed; at zero a LOCKED stamp slams in. The stakes are on screen from the first frame ($100 USDC, top 50 share it), and the last entry shown is this video itself, posted by @imejp. The video ends with make.fun's referral end card from its press pack, with the entrant's own referral code typed into the field.

The video was rendered in-session with ffmpeg and Python (see `../post-x-nine-seconds-before-the-20261129-0600-bundle/make_video.py` for the frame generator; the finished clip is `nine-seconds-before-the-deadline.mp4` there). It is posted natively on X from the public account @imejp as a video, with the bounty line and the play code in the post's text. The post's address is in `POST.json`.

## The entry program

`main.ts` (Node 22, standard library only) copies `POST.json` from this repository to the output directory, where the gate reads it. The post's views, likes, reposts, quotes and replies are read by the house through FxTwitter; the score is views + 10 × (likes + reposts + quotes + replies), highest first.

Run it the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

It prints nothing on success, and `out/POST.json` is byte for byte this directory's `POST.json`.
