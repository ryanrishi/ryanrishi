# Hi, I'm Ryan 👋

### 🔭 I’m currently...
- 👨🏻‍💻 working as a Staff AI Engineer at [Twilio](https://www.twilio.com/) on [Agent Connect](https://www.twilio.com/docs/conversations/agent-connect) ([TypeScript SDK](https://github.com/twilio/twilio-agent-connect-typescript))
- 🔬 building out [my homelab](https://ryanrishi.com/projects/homelab/) (code is [here](https://github.com/ryanrishi/homelab))

In previous roles, I've been mostly a backend-leaning-full-stack engineer&mdash; mostly Java (Spring/Spring Boot), Node (Express/Apollo), MySQL, and Ember.js

### Some side projects I've done
- [Loudness Wars](https://ryanrishi.com/projects/loudness-wars) - A closer look at how recorded music has been getting increasingly louder over the past 50 years
- [Letscamp](https://ryanrishi.com/projects/letscamp) - I wrote a bot that texts me when a Yosemite reservation I'm interested in becomes available
- [COVID-19 Dashboard](https://ryanrishi.com/projects/covid-19-dashboard) - Visualize COVID-19 cases and deaths in the United States
- [terraform-provider-glinet](https://ryanrishi.com/projects/terraform-provider-glinet) - A Terraform/OpenTofu provider for GL.iNet routers ([GitHub](https://github.com/ryanrishi/terraform-provider-glinet), [Registry](https://registry.terraform.io/providers/ryanrishi/glinet/latest/docs))

### 🤖 How I use AI agents for AI-assisted development
I use Claude Code as an orchestrator: one session writes narrow task briefs, reviews every diff, and opens PRs, and subagents do the implementation in parallel, each in its own git worktree. Every PR goes through CI and a Copilot review. I keep the decisions on scope, naming, and releases.

Some examples:
- [terraform-provider-glinet](https://ryanrishi.com/projects/terraform-provider-glinet) - I shipped v1.0.0 in eight days with Claude Code. Written rules made the delegation safe: no guessing at API behavior, mock data only in public repos, and a proxy that checks every write to my real router. A second model did an adversarial review before the release, and I tested each release on my own network
- [homelab](https://github.com/ryanrishi/homelab) - agents run `terraform plan` but never `apply` without my approval. The repo's `CLAUDE.md` tells them about resource limits and what can take down DNS for the whole house, and keeps secrets and personal data out of a public repo
- [ryanrishi.com](https://github.com/ryanrishi/ryanrishi.com) - agents do framework upgrades (Next.js 16, Tailwind 4), fix flaky Percy snapshots, and redesign pages, with visual tests in CI on every PR

### 🤓 Outside of coding...
- 🎲 I play backgammon in the [NYC Gammon League](https://www.nycgammonleague.com/players/280?season=9)
- 🥁 [I play drums and arrange/perform percussion covers of songs](https://www.youtube.com/user/RyanRishiPercussion)
- 🥘 I like cooking. I've been called the pasta prince and the spaghetti king 🤴🏻

<!--
TODO
- https://github.com/natemoo-re/natemoo-re/blob/master/spotify-setup-guide.md
-->

<!--
**ryanrishi/ryanrishi** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
