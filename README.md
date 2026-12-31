<p><a href="https://khalidahammed.com"><picture><source type="image/avif" media="(max-width: 600px)" srcset="profile/banner-phone.avif"><source type="image/avif" srcset="profile/banner.avif"><source media="(max-width: 600px)" srcset="profile/banner-phone.webp"><img src="profile/banner.webp" width="100%" alt="AI that works in real products. Open to remote roles. A black hole with a ring made of source code."></picture></a></p>

I build mobile and web apps and the AI features inside them. I like doing the whole thing, from the first sketch to the day people can open it.

From July 2025 to June 2026 I was a Full-Stack Software Engineer at [Liftoff (GymBros Inc.)](https://liftoffrank.com), a fitness app with 4M+ members. I built its iOS widgets, Live Activities and Apple Health sync. I also designed and built the core of the camera engine in [Jump AI](https://apps.apple.com/us/app/jump-ai-jump-higher-faster/id6748652914), which watches you jump and works out how high you went.

In open source I have [19 merged pull requests](https://github.com/VecterAI/reacher-x/pulls?q=is%3Apr+author%3Akhalid999devs+is%3Amerged) in 🆁&nbsp;[ReacherX](https://github.com/VecterAI/reacher-x), an AI people search. My biggest contributions are the search benchmark harness and the CSV export feature.

Here is [a short video of me](https://youtu.be/Jpi2ndPsRYU) and my email is [khalidahammeduzzal@gmail.com](mailto:khalidahammeduzzal@gmail.com).

<br>

<p><a href="https://focusbond.online"><picture><source type="image/avif" media="(max-width: 600px)" srcset="profile/focusbond-phone.avif"><source type="image/avif" srcset="profile/focusbond.avif"><source media="(max-width: 600px)" srcset="profile/focusbond-phone.webp"><img src="profile/focusbond.webp" width="100%" alt="FocusBond. Focus with friends. Leave and everyone sees. focusbond.online"></picture></a></p>

This is my newest app and I built all of it alone. Up to six friends share one room and one timer. The server only sends the time when the session ends. Each device checks how far its own clock is off and counts down alone, so everyone sees the same second. I also made [a short 3D film](https://youtu.be/UbxfjLQMulA) about it.

<br>

<p><a href="https://www.tieproof.app"><picture><source media="(max-width: 600px)" srcset="profile/tieproof-phone.webp"><img src="profile/tieproof.webp" width="49.9%" alt="TieProof. Know it ties before you send it. tieproof.app"></picture></a><a href="https://scamoffer.com"><picture><source media="(max-width: 600px)" srcset="profile/scamoffer-phone.webp"><img src="profile/scamoffer.webp" width="49.9%" alt="ScamOffer. Is this job offer a scam? scamoffer.com"></picture></a><a href="https://www.npmjs.com/package/react-native-pose-detection"><picture><source media="(max-width: 600px)" srcset="profile/pose-phone.webp"><img src="profile/pose.webp" width="49.9%" alt="react-native-pose-detection. 33 body points, live on the phone. Install it from npm"></picture></a><a href="https://play.google.com/store/apps/details?id=app.piccove"><picture><source media="(max-width: 600px)" srcset="profile/piccove-phone.webp"><img src="profile/piccove.webp" width="49.9%" alt="Piccove. Shoot it sorted. Find it by a word. Google Play"></picture></a></p>

**TieProof** compares a slide deck with the spreadsheet behind it and shows the numbers that don't match. I'm building it with one co-founder. The matching, the number checks and the AI part are mine. You can open [a sample report](https://tieproof.app/sample).

**ScamOffer** marks the lines in a job offer that look like a scam and says why. It reads any language and it's free.

**react-native-pose-detection** is native Swift and Kotlin with a TypeScript API. It times every detection, picks a speed the phone can hold and slows down when the phone gets warm. It has 5,300+ downloads. The code flying around in the banner is [from this package](https://github.com/khalid999devs/react-native-pose-detection).

**Piccove** sorts your photos by topic and finds them by the words in them. It has no internet permission, so it can't send your photos anywhere.

<br>

## Open source

<p><a href="https://github.com/VecterAI/reacher-x"><img src="https://nmx18xidmv.ufs.sh/f/uF4FhwZJse4NjWln2ALdRUbNB9YDEkfAzpviJgo7C1xGF4nO" width="100%" alt="Khalid Ahammed, Contributor #005 at ReacherX"></a></p>

🆁&nbsp;**[ReacherX](https://github.com/VecterAI/reacher-x)** (Contributor #005, [19 merged PRs](https://github.com/VecterAI/reacher-x/pulls?q=is%3Apr+author%3Akhalid999devs+is%3Amerged)). I built the [CSV export feature](https://github.com/VecterAI/reacher-x/pull/292) ([write-up](https://www.reacherx.com/blog/export-people-to-csv)), which handles instant in-browser downloads for small lists and resumable background exports up to 200,000 rows, load-tested against 100,100 rows. I also built the [people search benchmark harness](https://github.com/VecterAI/reacher-x/pull/149) and fixed LinkedIn enrichment and qualification recovery issues.

<br>

## How I work with AI

AI reads messy files well but it doesn't notice its own mistakes. So in my products it reads and explains, and normal code makes the decision. In TieProof an explanation is thrown away if it uses a number that wasn't in the files or gets the maths wrong.

I test the AI like any other part. Almost a quarter of ScamOffer's AI explanations were failing and the log only said "provider error". I replayed those calls and saw that the model used its whole token limit on reasoning before it wrote a word. I turned the reasoning off and the next run had no failures.

I run models on the device when I can. Piccove and the pose package both do that and both work offline.

I build with coding agents too. They follow rules I write down, every big decision is saved with its reason and nothing goes live if a test fails.

<br>

## Also here

[**SourceRipple**](https://github.com/khalid999devs/SourceRipple) watches the API docs your product depends on and tells you which of your services a change will touch. It has an MCP server, so an AI agent can ask it too. I built it with two teammates in Java, Spring Boot and React.

[**22 bit computer**](https://github.com/khalid999devs/simple_22-bit-computer) is a small computer I built from logic gates to see how a CPU works inside. It has its own adders, registers, control unit and memory and it runs the programs you load into it.

<br>

## Tools

**AI** &nbsp; LLM apps, agents, tool calling, evals, embeddings, MCP, MediaPipe, OCR, computer vision<br>
**Mobile** &nbsp; React Native, Expo, Swift, SwiftUI, Kotlin, Flutter, native modules, widgets, HealthKit<br>
**Web** &nbsp; TypeScript, React, Next.js, Node.js, Express, Tailwind CSS, Three.js<br>
**Backend** &nbsp; Python, FastAPI, PostgreSQL, Prisma, Java, Spring Boot<br>
**Cloud** &nbsp; Cloudflare Workers, Durable Objects, Google Cloud Run, Vercel, Docker, GitHub Actions
