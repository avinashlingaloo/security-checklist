# Security Checklist

An interactive, single-file security posture assessment tool for development teams. Configure your tech stack, toggle security controls, and get a scored assessment with prioritised action items.

## Features

- **Stack Configurator** — Select your frontend, backend, database, cloud, and CI/CD tools. Controls adapt their guidance to your specific technologies.
- **8 Presets** — One-click stack configurations for MERN, Next.js+Vercel, React Native+Expo, Django+AWS, Vue+Laravel, Angular+.NET, Flutter+Firebase, and more.
- **36 Security Controls** across 6 categories — Client Data Protection, Authentication & Access, Application Security, Cloud Infrastructure, Supply Chain & CI/CD, Incident Readiness.
- **Weighted Scoring** — Each control is weighted by risk impact. Categories show traffic-light status (Covered / Partial / Gap).
- **Prioritised Actions** — Unchecked controls are sorted into Quick Wins, Sprint Work, and Projects.
- **Two Export Modes** — Copy an Executive Summary (for leadership) or a Claude/AI Prompt (for deeper analysis).
- **MITRE ATT&CK References** — Each control maps to relevant MITRE technique IDs.
- **Zero Dependencies** — Single HTML file, no build step, no external JS. Just open `index.html`.

## Usage

```bash
open index.html
```

Or double-click the file. Works in any modern browser.

1. **Configure your stack** — Pick a preset or select technologies individually
2. **Toggle controls** — Check off what you already have in place
3. **Review your score** — See overall posture and per-category status
4. **Act on gaps** — Follow the prioritised action items
5. **Export** — Copy the summary for stakeholders or the prompt for AI-assisted remediation planning

## Adding Your Own Stack Preset

Edit the `PRESETS` array in `index.html`:

```js
{ id: 'my-stack', label: 'My Stack', techs: ['React', 'FastAPI', 'PostgreSQL', 'AWS', 'GitHub Actions'] }
```

## Adding Stack-Specific Guidance

Each control supports a `stackVariants` map. Add a key matching a technology name:

```js
{
  id: 'enc-rest',
  name: 'Database encryption at rest',
  desc: 'Data encrypted on disk using managed encryption',
  stackVariants: {
    'PostgreSQL': { desc: 'PostgreSQL data encrypted on disk (managed encryption)' },
    'YourDB': { desc: 'Your custom guidance here' }
  }
}
```

## License

MIT
