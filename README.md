## Soe Min Thein · Mobile Engineer (iOS & Flutter)

I've been shipping iOS and Flutter apps since 2019: e-commerce, streaming, learning apps, and the
kind of enterprise systems that quietly replace a company's spreadsheets. I care about how an app
holds up long after launch, so I lean on clean architecture and real test coverage, and I keep
the code boring enough for the next person to move fast in it.

I'm currently a **Mobile Developer at Mega Z**, building a four-app ERP, and I'm open to
full-time roles and freelance work.

**Portfolio: [soeminthein.vercel.app](https://soeminthein.vercel.app/)**

## Shipped apps

Most of my production code lives in company repos, so here are the apps themselves:

| App | What it is | Stack | Get it |
|---|---|---|---|
| **GCK** (2026) | An ERP that unifies admin, shareholders, sales and warehouse: role-based access, voucher pipelines, live inventory and finance reporting, on mobile, tablet and desktop. | Flutter, Clean Architecture | [App Store](https://apps.apple.com/us/app/gck/id6762456506) · [Google Play](https://play.google.com/store/apps/details?id=com.trading.gck) |
| **Fight Zone** (2026) | A gym in the members' pockets: class schedules, a technique video library and package purchases, kept current over WebSocket. | Flutter, Bloc, widget tests | [App Store](https://apps.apple.com/us/app/fight-zone-fitness/id6803832741) · [APKPure](https://apkpure.com/p/com.play.fight_zone) |
| **Breakthrough** (2026) | A learning app: course discovery, progress tracking, Vimeo and YouTube lessons with offline downloads, and audiobooks that keep playing in the background. | Flutter, Bloc, Clean Architecture, Drift | [App Store](https://apps.apple.com/us/app/breakthrough-myanmar/id6814717971) |
| **Mega Z ERP** (2023–now) | Four connected apps (HR, Kitchen, Waiter, Customer), synced over WebSocket so the whole floor sees the same order at the same moment. | Flutter, Riverpod, WebSocket, Bitrise | [App Store](https://apps.apple.com/us/app/megaeasez-hr/id6758825547) · [TestFlight](https://testflight.apple.com/join/FBHY5gcp) |
| **Tmovies** (2024–25) | Streaming with offline downloads, picture-in-picture and a custom player, shipped to Android, iOS and Android TV from one codebase. | Flutter, method channels | [Google Play](https://play.google.com/store/apps/details?id=com.thebillionaire.movie_server) · [TestFlight](https://testflight.apple.com/join/uqbpmpss) |
| **Slazh** (2021–23) | Fashion e-commerce on iOS: secure payments, Core Animation transitions, and a cart that survives a dropped connection mid-checkout. | Swift, UIKit, Realm | [App Store](https://apps.apple.com/us/app/slazh/id6447933375) · [Google Play](https://play.google.com/store/apps/details?id=com.slazh.ecommerce) |

## Currently: AI-assisted engineering

I'm working through Stanford's [CS146S: The Modern Software Developer](https://themodernsoftware.dev/)
as a self-study, and I do the assignments as mobile projects where I can. Highlights so far:

- **[flutter-agent-skills](https://github.com/soemintheinsmt6/flutter-agent-skills):** Claude Code
  skills for Flutter, each tested in fresh sessions, with and without the skill.
  - `flutter-feature` builds features test-first and proves the new tests fail without the change.
  - `bloc-bug-repro` and `riverpod-bug-repro` triage bug reports on those libraries, with a
    reproducing test and an evidence-backed verdict.
- **[mini-agent](https://github.com/soemintheinsmt6/mini-agent):** a ~350-line coding agent that
  runs on a local model. I hardened it after a security review: 27 prompt-injection trials, and a
  fix for an approval prompt that could hide what a file write would do.
- **Open source:** I wrote an `AGENTS.md` for riverpod. With it, an agent got past a broken
  toolchain and ran the 84 code-generator tests it couldn't run before. Testing it surfaced a
  build-script bug, which I reported as [riverpod#4969](https://github.com/rrousselGit/riverpod/issues/4969).

My notes and assignment writeups go public when the course ends.

## Experience

- **Mobile Developer, Mega Z** (2023–now): a four-app Flutter ERP on one shared architecture,
  real-time sync over WebSocket, split-screen tablet layouts, and Bitrise pipelines for every app.
- **iOS Developer, Slazh** (2021–23): owned a production e-commerce app end to end, from
  architecture to store release, including secure payment processing.
- **Junior iOS Developer, Swan Arr Electronics** (2019–21): shipped features across several iOS
  apps in an Agile team.

## Tech stack

**iOS:** ![Swift](https://img.shields.io/badge/Swift-F54A2A?style=flat&logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-007AFF?style=flat&logo=swift&logoColor=white) ![UIKit](https://img.shields.io/badge/UIKit-2396F3?style=flat&logo=apple&logoColor=white) ![Combine](https://img.shields.io/badge/Combine-007AFF?style=flat&logo=swift&logoColor=white) ![RxSwift](https://img.shields.io/badge/RxSwift-B7178C?style=flat&logo=reactivex&logoColor=white) ![XCTest](https://img.shields.io/badge/XCTest-007AFF?style=flat&logo=apple&logoColor=white)

**Flutter:** ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white) ![Riverpod](https://img.shields.io/badge/Riverpod-0553B1?style=flat&logo=flutter&logoColor=white) ![Bloc](https://img.shields.io/badge/Bloc-02569B?style=flat&logo=flutter&logoColor=white) ![Provider](https://img.shields.io/badge/Provider-02569B?style=flat&logo=flutter&logoColor=white)

**Data:** ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white) ![Drift](https://img.shields.io/badge/Drift-0175C2?style=flat&logo=dart&logoColor=white) ![Core Data](https://img.shields.io/badge/Core%20Data-007AFF?style=flat&logo=apple&logoColor=white) ![Realm](https://img.shields.io/badge/Realm-39477F?style=flat&logo=realm&logoColor=white) ![ObjectBox](https://img.shields.io/badge/ObjectBox-40C4FF?style=flat&logo=databricks&logoColor=white)

**Backend and APIs:** ![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=flat&logo=firebase&logoColor=white) ![REST API](https://img.shields.io/badge/REST%20API-009688?style=flat&logo=fastapi&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat&logo=socketdotio&logoColor=white)

**Tooling:** ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Bitrise](https://img.shields.io/badge/Bitrise-683D87?style=flat&logo=bitrise&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=claude&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0A0FFF?style=flat&logo=jira&logoColor=white)

**Practices:** `Clean Architecture` `MVVM` `Repository Pattern` `SOLID` `Dependency Injection` `TDD`

## Certifications

- Meta iOS Developer (Meta)
- Developing Mobile Apps with Flutter (IBM)
- iOS App Development with Swift (University of Toronto)
- Test-Driven Development (LearnQuest)
- Claude Code in Action (Anthropic)

[All certificates →](https://soeminthein.vercel.app/)

## Reach me

[![Portfolio](https://img.shields.io/badge/Portfolio-212121?style=flat&logo=aboutdotme&logoColor=white)](https://soeminthein.vercel.app/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/soemin-thein) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=flat&logo=facebook&logoColor=white)](https://facebook.com/soemin.thein.16696) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white)](https://instagram.com/soemin_thein) [![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/soeminthein_)

Off the clock, I play competitive football.
