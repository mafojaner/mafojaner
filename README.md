<h1 align="center">Reitumetse Mafojane</h1>

<p align="center">
  Second-year BSc Computer Science at Eduvos, finishing 2027 &nbsp;·&nbsp; Johannesburg<br>
  <b>Heading for AI solutions architecture: integration, cloud and data</b>
</p>

<p align="center">
  <a href="https://tumi-devs-portfolio.vercel.app"><b>Portfolio and write-ups</b></a>
  &nbsp;·&nbsp;
  <a href="https://citadelfitness.app">Citadel Fitness</a>
  &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/mafojaner">LinkedIn</a>
</p>

---

> Most of what I can actually do, I learned by building something that then broke in a way
> I had to understand.

## Where I am, precisely

Being exact about this is more useful to you than a list of buzzwords, so:

| | |
| --- | --- |
| **What I have** | Artificial Intelligence Techniques at 97%, my highest mark across nineteen modules. One domain modelled relationally, as documents and as a graph. A production PostgreSQL backend I designed and secured. Cloud architecture coursework against Well-Architected principles |
| **What I do not have yet** | A shipped generative AI system. My AI modules are **classical** AI: search algorithms, agent architectures, Bayesian networks, first-order logic closed by resolution. Real foundations, and not the same thing. Closing that through 2027, in public, starting with AWS Certified AI Practitioner |
| **What Citadel is not** | It was **built with** AI-assisted development using Claude. There is no model in the product. That line is about how the code was written, not about what it does |

What interests me is not building models but connecting them: how an AI service gets wired
into a business system, what data it sits on, who may see that data, and what it costs to
run.

## Built

### Citadel Fitness

An Android app for gym beginners, on Google Play, directed on my own from concept to
release. The interesting half is underneath the app.

**Rewards, tiers and quotas are decided in security-definer SQL, not in the client.**
Whoever is holding the phone can reach anything the client decides, so the authorisation
lives at the data layer instead.

**I audited the product against its own claims.** A checklist item marked verified turned
out to be a migration that had never run, and backup retention could outlive the deletion
window the privacy policy promises. Neither drifts unnoticed now: a 42-check probe
re-derives the security claims against the live backend, and a test fails when the
retention number and the policy disagree.

<details>
<summary><b>How the rest of it is put together</b></summary>

<br>

| | |
| --- | --- |
| **Data** | PostgreSQL across 105 migrations, row-level security on every table |
| **Integration** | 20 Deno edge functions covering the admin, billing and email paths. RevenueCat for billing, wired up and switched off at the key; Sentry for crashes; PostHog for analytics |
| **App** | TypeScript with React Native and Expo, iOS and web building from the same source. React Navigation, Zustand, offline persistence, native notifications, secure store |
| **Quality** | 1 200 Jest tests, type checking and linting on every push and again in GitHub Actions |
| **Operations** | EAS Build on four profiles, Sentry, PostHog |
| **Website** | citadelfitness.app and the developer dashboard are hand-written HTML, CSS and JavaScript on Vercel, every third-party script vendored and hash-checked so the Content Security Policy can stay strict |

The workout draft is persisted to device storage, because Android closes backgrounded apps
and a lifter who takes a call mid-session should not come back to an empty screen.

</details>

## Coursework, done by hand

Nine written reports, with the code and the marks, are on
[the portfolio](https://tumi-devs-portfolio.vercel.app). The four closest to where I am
going:

| Write-up | What it shows |
| --- | --- |
| **Database paradigms** | One library modelled three times over, in Oracle, MongoDB and Neo4j, so the trade-off is tested rather than quoted. Choosing the shape of the data is most of the work in any retrieval system |
| **Applied AI techniques** | Uniform cost, greedy best-first and A\* compared on one graph, a Bayesian network for loan default, first-order logic closed by resolution. Classical AI, and the module I scored highest in |
| **Cloud architecture** | A multi-region platform on AWS, with the VPC half provisioned in the console rather than drawn in a diagram |
| **Smart campus software design** | Two systems designed against SOLID, then argued against rather than defended: the evaluation names the bottleneck the design creates |

Scenario write-ups are hypothetical teaching cases, not client work, and say so on the page.

## The code

| Repository | What is in it |
| --- | --- |
| [database-paradigms](https://github.com/mafojaner/database-paradigms) | The Oracle schema and procedures, the Mongo collections, the Neo4j dump |
| [cpp-phonebook-and-utilities](https://github.com/mafojaner/cpp-phonebook-and-utilities) | A file-backed phonebook and two console utilities |
| [cpp-console-programs](https://github.com/mafojaner/cpp-console-programs) | Four C++ console programs, standard library only |
| [it-support-networking-fundamentals](https://github.com/mafojaner/it-support-networking-fundamentals) | A scenario-based support and networking write-up |

## What I work with

Grouped by what it is for, rather than by technology family.

| Area | What I use |
| --- | --- |
| **Data and knowledge systems** | PostgreSQL and Supabase, Oracle with PL/SQL, MongoDB, Neo4j and Cypher; relational, document and graph modelling of the same domain; database design, row-level security |
| **Integration and APIs** | Serverless functions, third-party services integrated behind a live product, authentication and authorisation flows, third-party APIs in client websites |
| **Cloud** (coursework) | AWS using EC2, ECS, VPC, Aurora, CloudFront and Route 53, against Well-Architected principles |
| **AI** (academic) | Search algorithms, agent architectures, Bayesian networks, resolution proofs; AI governance, bias and data protection |
| **Programming** | TypeScript, SQL, C#, C++, JavaScript, HTML, CSS, MicroPython, PHP. Python and Java at foundation level |
| **Security and governance** | Row-level security, security-definer SQL, secrets handling, Content Security Policy, two-factor authentication, POPIA-aware retention |
| **Delivery** | Git and GitHub, GitHub Actions, Jest, Vercel, EAS Build, Sentry, PostHog |
| **Foundations** | Linux on VirtualBox and shell scripting, LAN/WAN/WLAN design and Cisco Packet Tracer, React Native, Raspberry Pi and Arduino, PC assembly |

**Currently studying:** Network Security · Data Structures and Algorithms in C# · Digital
Electronics and Microcontrollers

**Next:** Python to working level, then AWS Certified AI Practitioner.

## Before university

I ran a photography business, booking three or four clients a month, and then My Port,
doing technology work for small businesses: websites, databases, hosting, business plans
and audits. Both taught me things a module cannot: what a client means as opposed to what
they say, what to charge, and when to say no.

---

<p align="center">
  16 distinctions out of 19 modules passed &nbsp;·&nbsp; Top Achiever Award, Eduvos, 2026
</p>

<!--
  DESIGN NOTES, so nobody undoes this by accident.

  REWRITTEN 30 NOVEMBER 2026 for the move towards AI solutions architecture. The previous
  version led with "Heading for IT support, cloud and infrastructure". Full reasoning in
  AI_PIVOT_AUDIT.md at the repository root of the portfolio workspace.

  THE "WHERE I AM, PRECISELY" TABLE IS THE POINT OF THIS REWRITE. Do not soften it and do
  not delete it. It does three jobs at once:
    - It puts the 97% at the top, which is the strongest honest claim available.
    - It says out loud that the AI modules are CLASSICAL AI. Someone who knows the field
      would work this out in one question; saying it first turns a weakness into evidence
      of self-awareness.
    - It kills the Citadel misreading before anyone makes it. Citadel was BUILT WITH AI
      assistance and contains NO model. Conflating those two is the single most damaging
      thing that could appear on this profile, and it is one word away at all times.

  Every other visual element is still doing a job:
    - The centred header is the three-second answer: who, where, heading for what.
    - The pull quote is the one line that is hers and nobody else's.
    - Citadel's two "why" paragraphs are above the fold; the stack table is behind
      <details> so depth is one click away instead of a wall.
    - Tables exist because comma-separated prose does not scan.

  ORDERING CHANGED, NOTHING DELETED. Coursework now leads with database paradigms and
  applied AI; the code table leads with database-paradigms. The C++ and IT support repos
  are still listed and still public. They are last because they are the weakest signal for
  this direction, not because they are bad work.

  WHAT IS DELIBERATELY NOT HERE, and why:
    - Shields.io language badges. They cannot express "Python at foundation level", so
      they would make the page less honest, not more attractive.
    - GitHub stats, streak and trophy cards. They measure commit frequency, not work.
    - A header banner image. It would need to work in dark and light mode and carry no
      information either way.
    - Any claim of generative AI, LLM, RAG or agent experience. There is none yet. The day
      there is, it goes under a new "Built" entry with the architecture and the cost, and
      the "What I do not have yet" row gets rewritten rather than quietly removed.

  STILL OPEN: none of the four repositories has a GitHub description. Draft text for all
  four is in AI_PIVOT_AUDIT.md follow-up. Set it with the gear beside "About" on each repo
  page. The description is the one line a visitor reads before deciding to click.

  PINNING: the four are pinned in the order of "The code" table above. Once an AI
  integration repository exists it gets pinned FIRST and cpp-console-programs comes off.

  Git-CS and MD-GUIDE stay active, her decision on 25 November 2026. Do not raise it again.
  tumi-devs-portfolio stays PRIVATE, her decision on 25 November 2026. The site is linked
  twice above, which is what a reader wants: the work, not the repository that builds it.

  CHECK THE PREVIEW TAB BEFORE COMMITTING. The <details> block and the tables render
  correctly on github.com but not in every editor.
-->
