# A Good Fit: V2 developer handoff

**For:** Jonah · **From:** Marv · **As of:** Fri Dec 18, 2026 · **Launch:** Juneteenth ride, Sat June 19, 2027

V2 (the Pine & Persimmon restyle) is approved by Shari, and you're clear to restart the build. This page covers what changed, where to see it, what's locked, what you can start now and what's still waiting on a decision.

## 1. Where to look

| What | Link |
| --- | --- |
| V2 app prototype (every member screen) | https://mmsllc17.github.io/agoodfit/v2/ |
| Partner portal (working React app, desktop and phone) | https://mmsllc17.github.io/agoodfit/portal/ |
| V1 prototype (for comparison only) | https://mmsllc17.github.io/agoodfit/ |
| Repo | https://github.com/mmsllc17/agoodfit |
| Portal code and how to run it | [portal-app/README.md](portal-app/README.md) |
| Design tokens (Pine & Persimmon) | [portal-app/src/styles/tokens.json](portal-app/src/styles/tokens.json) |

**Jump to a screen:** add the screen name after `#`, for example `/v2/#Main`, `/v2/#You-Plus`, `/v2/#Community-Events`. Screen files are in [`v2/screens/`](v2/screens/) (42 screens). On a phone, the `Biz-*` screens open the responsive portal instead.

**Portal sample logins** (any password): Lumen Yoga Studio (Pro), Ironside Strength (Starter), GoodCo (house account, super admin). The login page lists the rest.

## 2. What wins when sources disagree

The Technical Requirements doc (Oct 29) is still the spec for behavior, but V2 and the decisions below replace these parts of it:

| Tech requirements said | Now |
| --- | --- |
| Olive palette, Fraunces headings | Pine `#0E3B2E` primary, persimmon `#C93A18` accent, crimson `#B4233C` for danger, cool neutrals (`#F4F7F5` page, `#E3E8E6` lines). Inter Tight 800 for headings, no Fraunces. Use the token names in `tokens.json`. |
| Interests: max 3, More = Pilates, HIIT, CrossFit | Max 5. One 16-item list shared by onboarding and Edit Profile. "Stationary" is now **At-home & indoor**; More includes Pilates, HIIT, CrossFit, Swimming, Tennis, Dance. |
| Hosting community rides is Plus only | Hosting is **free up to 25 spots**. Plus unlocks bigger events (up to 60), co-hosts and weekly repeats. |
| Only partner businesses can start a club | **Anyone can start a club.** Personal clubs have light checks: verified phone, account 7+ days old, 1 club per member. Both partner tiers can run a club. |
| Business portal is a desktop web app | Portal launches on **desktop and mobile**. Business is a mode on the member's personal login, with an Instagram-style switch in You. Partner signup supports online / no fixed location, an optional address and coach, virtual and creator categories. |
| Placeholder prices ($49 / $129 / $299) | **Pricing set A**, locked (see section 3). |
| Generic "wave" and "Kudos" | Hellos match intent: fist bump (fitness), wave (friends), high five (A Good Match). "Props" everywhere, never "Kudos". |
| (not in the doc) | **Apple Health / Google Health Connect import** (Settings > Connected apps, feed posting off by default) and a one-tap **"I showed up"** event check-in. Both are launch scope. |

Still true from the doc: 21+ server-enforced age gate (Shari agreed, it stays), server enforces every plan and permission rule, safety menu and report flows, privacy rules for business data.

## 3. Decisions locked (12/18)

**Pricing set A.** Use these numbers everywhere: app, portal, store listings, billing.

| Product | Price | What it includes |
| --- | --- | --- |
| Plus (member) | $7.99/mo or $59.99/yr, 7-day free trial | Unlimited routes, offline maps, advanced stats, host tools (events over 25 spots, co-hosts, repeats) |
| Partner Starter | $49/mo | Partner profile, unlimited events (including a club), basic results (views, taps, RSVPs). Featuring is paid per event. |
| Partner Pro | $149/mo | Everything in Starter, plus 4 featured events a month included, full results (show-up rate, cost per RSVP) and team roles |
| Spotlight | $29 for 3 days | Feature one event (Starter, or Pro past its 4) |
| Boost | $79 for 7 days | Feature one event (Starter, or Pro past its 4) |

Billing rules: there is no free "pay as you go" partner tier. Starter billing starts once the business is verified. Featured events are charged only after approval. The GoodCo house account has no billing and free featured events.

**Free for members:** record, routes, clubs and events, chats, Fit Buddies, A Good Match and hosting (up to 25 spots). Personal clubs are free.

**Partner portal launches on desktop and mobile.**

## 4. What changed in V2 today (12/18)

| Commit | Change |
| --- | --- |
| [77a02c6](https://github.com/mmsllc17/agoodfit/commit/77a02c6) | Shari's ready-now fixes: Create account age hint matches the birthday step; Stationary renamed At-home & indoor and More expanded; Edit Profile interests use the onboarding list with a limit of 5; "RSVP to a first meetup"; warm greige fills swapped for cool neutrals and the photo placeholder uses a pine tint; sample content moved from October/Halloween to a June week; Host an event adds Pickleball, Tennis and Class, and non-route activities hide Route and No-drop. |
| [10af923](https://github.com/mmsllc17/agoodfit/commit/10af923) | Pricing set A in the app: Plans line, Feature an event packages, Partner Pro on portal screens. |
| [7dc8a9b](https://github.com/mmsllc17/agoodfit/commit/7dc8a9b) | Portal: Starter and Pro tiers, Pay as you go removed, club open to both tiers, Pro-only locks on Starter, phones open the responsive portal instead of a "desktop site" message. |
| [4f07667](https://github.com/mmsllc17/agoodfit/commit/4f07667) | Portal restyled to Pine & Persimmon (tokens remapped, Inter Tight headings). |

## 5. Build tasks you can start now

These need no further decisions. All are already reflected in the V2 prototype, so match it.

**Carry Shari's fixes into the real build**
- [ ] Create account: age copy matches the birthday step (no "A Good Match shows your age only").
- [ ] Interests: one shared 16-item list, limit 5, in onboarding and Edit Profile. "At-home & indoor" label. More includes Pilates, HIIT, CrossFit, Swimming, Tennis, Dance.
- [ ] New member checklist: "RSVP to a first meetup".
- [ ] Theme from Pine & Persimmon tokens. No warm greige (`#F2EFEA`, `#F7F5F1`) anywhere; photo placeholder uses the pine tint.
- [ ] Non-route activities (yoga, pickleball, tennis, class) never ask for a route or show No-drop, in Host an event and anywhere else events are created.
- [ ] Seed and demo content set in spring/summer. Keep June 19–20 clear of sample partner events (that's the launch moment, which Shari owns).
- [ ] Pricing set A in every screen, the billing integration and store products.

**Partner portal**
- [ ] Use `portal-app/` as the front end. It runs on sample data in `localStorage`; every write goes through `update()`. Swap those for API calls and enforce the same rules on the server (see "Connecting a real backend" in the README).
- [ ] Starter vs Pro gating on the server: featured-event allowance (4/mo on Pro), show-up rate and cost per RSVP (Pro), team roles (Pro).

**Confirm and tell Marv** (Shari asked)
- [ ] Record defaults to each member's top activity, not always Run.
- [ ] How location permission is requested for "I showed up" check-in, since it only opens when you're nearby.

**Design follow-ups (low priority, not blocking)**
- [ ] Shari finds the pastel icon circles in onboarding and Settings templated. Keep as is for now unless Marv sends a new icon style.
- [ ] Update the A Good Fit Design System to Pine & Persimmon. Until then, `portal-app/src/styles/tokens.json` is the source of truth for colors and type.

## 6. Pending decisions (don't build yet)

These are still with Marv. Each changes scope, so hold the related work until they're decided.

| Decision | What it affects |
| --- | --- |
| **Juneteenth MVP scope.** Shari's proposed core: onboarding, clubs, events and check-in, chats, Fit Buddies, A Good Match, Plans and the partner portal. Segments, leaderboards, Training and Challenges would move to v1.1. | Whether to build Performance (Segments, Challenges, Training) for launch. **Suggest building those last** so they're easy to cut. A Good Match can also slip past launch if the schedule tightens. |
| **Safety gating.** Require a profile photo before A Good Match and before messaging in Fit Buddies; add photo/selfie + age verification for A Good Match; pick a verification vendor. | Onboarding photo step (optional today), Fit Buddies messaging, A Good Match entry, verified badge, a light safety prompt before the first meetup. |
| **Launch market and waitlist.** Shari suggests Brooklyn, with GoodCo as the flagship club and seeded partners. Open: whether to gate signups with a waitlist or invite flow. | Sign-up flow, seed data, location defaults, legal review of the launch state. |
| **Analytics tool.** | Which SDK to install. The launch metrics to instrument from day one: activation (joined a club or RSVP'd within 7 days), show-up rate, week 4 retention, Plus conversion, partner conversion. Keep A Good Match analytics separate and minimal. |
| **Refreshed timeline.** Gate 2 (V2 sign-off) slipped past Dec 11, so your restart date and the milestones to June 19 (beta, store review) move. | Your schedule. Marv will send updated dates. |

**After those decisions** (Shari's "after alignment" list, not yet approved):
- Rework Home to lead with upcoming plans, clubs and people; move the This Week mileage card lower or into You.
- Show-up features: a show-up streak, a show-up count on profiles, a nudge after each check-in.
- Safety gating and verification (per the decision above).
- Fit Buddies cards lead with shared activities, neighborhood and schedule; performance stats optional.
- Leaderboards opt-in, softer segment copy (if Performance stays in launch).
- The Juneteenth launch moment (Shari is designing it).
- Instrument the launch metrics.
- Remove v1.1 features from the launch build.

Not for launch: whether A Good Match stays fully free (a pricing view for investors).

## 7. Questions

Send questions to Marv. Shari's full 12/18 notes are available from Marv if you want the page-by-page detail.
