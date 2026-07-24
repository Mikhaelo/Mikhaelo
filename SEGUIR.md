# Quem seguir no GitHub — Lista curada para nocturne

## 🇧🇷 Brasil — Top devs nacionais

```bash
# Rode no terminal (requer gh auth login)
gh api user/following -X PUT /user/following/filipedeschamps
gh api /user/following/zenorocha -X PUT
gh api /user/following/akitaonrails -X PUT
gh api /user/following/diego3g -X PUT
gh api /user/following/maykbrito -X PUT
gh api /user/following/rocketseat -X PUT
gh api /user/following/felipefialho -X PUT
gh api /user/following/fdaciuk -X PUT
gh api /user/following/brunosimon -X PUT
```

| Handle | Por quê seguir |
|--------|----------------|
| [@filipedeschamps](https://github.com/filipedeschamps) | Maior dev-educator BR, Node.js, YouTube, TabNews |
| [@zenorocha](https://github.com/zenorocha) | Criador do Dracula Theme, Developer Advocate Figma |
| [@akitaonrails](https://github.com/akitaonrails) | Lenda Ruby/Go Brasil, conteúdo técnico profundo |
| [@diego3g](https://github.com/diego3g) | Co-fundador Rocketseat, Node + React |
| [@maykbrito](https://github.com/maykbrito) | Rocketseat, JS/HTML/CSS de qualidade |
| [@felipefialho](https://github.com/felipefialho) | Frontend reference BR, CSS/JS |
| [@fdaciuk](https://github.com/fdaciuk) | JS/React, testing, clean code |

---

## 🌍 Mundo — Referências globais do seu stack

```bash
gh api /user/following/sindresorhus -X PUT
gh api /user/following/gaearon -X PUT
gh api /user/following/yyx990803 -X PUT
gh api /user/following/addyosmani -X PUT
gh api /user/following/nicowillis -X PUT
gh api /user/following/kossnocorp -X PUT
gh api /user/following/colinhacks -X PUT
gh api /user/following/tannerlinsley -X PUT
gh api /user/following/pmndrs -X PUT
gh api /user/following/supabase -X PUT
gh api /user/following/shadcn -X PUT
gh api /user/following/antfu -X PUT
gh api /user/following/patak-dev -X PUT
```

| Handle | Por quê seguir |
|--------|----------------|
| [@sindresorhus](https://github.com/sindresorhus) | +1000 pacotes npm, qualidade extrema |
| [@gaearon](https://github.com/gaearon) | Criador do React (Dan Abramov) |
| [@yyx990803](https://github.com/yyx990803) | Criador do Vue.js (Evan You) |
| [@addyosmani](https://github.com/addyosmani) | Performance web, Chrome team Google |
| [@nicowillis](https://github.com/nicowillis) | Vercel team, Next.js core |
| [@colinhacks](https://github.com/colinhacks) | Criador do Zod (você usa no projeto!) |
| [@tannerlinsley](https://github.com/tannerlinsley) | Criador do TanStack Query (você usa!) |
| [@supabase](https://github.com/supabase) | Org oficial — novidades do banco |
| [@shadcn](https://github.com/shadcn) | shadcn/ui — componentes mais usados |
| [@antfu](https://github.com/antfu) | Anthony Fu — Vite core, Vue, DX |
| [@patak-dev](https://github.com/patak-dev) | Vite core team |

---

## Como seguir em batch (PowerShell + gh CLI)

```powershell
# Instala gh se não tiver: winget install --id GitHub.cli
gh auth login

$users = @(
  "filipedeschamps","zenorocha","akitaonrails","diego3g","maykbrito",
  "felipefialho","fdaciuk","sindresorhus","gaearon","yyx990803",
  "addyosmani","colinhacks","tannerlinsley","supabase","shadcn",
  "antfu","patak-dev"
)

foreach ($u in $users) {
  gh api "/user/following/$u" -X PUT --silent
  Write-Host "✓ Seguindo $u"
}
```
