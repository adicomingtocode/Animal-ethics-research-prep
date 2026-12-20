# New papers for Research Radar

`papers.json` is how new papers reach the site. Whenever someone opens the site, it adds any item listed here that it hasn't added before. An item that was added and later deleted on the site isn't brought back. Entries can stay in the file; there's no need to remove old ones.

## Format

```json
{
  "updated": "2026-12-28",
  "items": [
    {
      "id": "js-2026-12-fischer-insect-welfare",
      "kind": "paper",
      "tab": "animal",
      "title": "Full title",
      "by": "Author One, Author Two",
      "year": "2026",
      "venue": "Journal name",
      "url": "https://doi.org/...",
      "tags": ["Invertebrates", "Moral status"],
      "summary": "Two or three sentences in your own words on the paper's main claim.",
      "why": "One sentence on why it matters for the thesis (optional).",
      "thesis": true,
      "source": "Journal scan",
      "added": "2026-12-28"
    }
  ]
}
```

- **id:** unique and never reused. Use the `js-YYYY-MM-` prefix plus a short slug.
- **kind:** `paper`, `preprint`, `book`, `report`, `post` (a blog post or long-form article), `video` or `event`.
- **tab:** `animal` for animal ethics (including insects, wild animals and AI and animals), `mind` for consciousness, metaethics, moral relativism, ontology and simulation, or `interest` for population ethics, suffering-focused ethics and other nearby work.
- **thesis:** `true` when the item bears on the thesis, "Emerging Frontiers in Longtermist Animal Ethics": invertebrates, wild animal welfare, AI and animals, longtermism, space and s-risks.
- **tags**, drawn from: Wild animal welfare, Wild animals, Farmed animals, Companion animals, Invertebrates, AI and animals, Digital minds, Longtermism, S-risks, Space governance, Moral status, Sentience, Consciousness, Metaethics, Simulation, Animal law & policy, Effective altruism, Welfare biology, Population ethics, Suffering-focused ethics, Moral relativism, Moral spillover, Moral circle, India, Religion & animals.
- **summary:** written in your own words. Never copy the abstract.

## Topics

Animal ethics; digital minds and moral spillover (how attitudes and moral concern transfer between animals, AI and other beings; moral circle expansion); animals in India (law, policy, culture, history, animal studies) and animals in Indian religions (Hinduism, Jainism, Buddhism, Sikhism, ahimsa, cow protection); population ethics; moral relativism and metaethics; suffering-focused ethics; consciousness (animal, insect and AI consciousness, theories of consciousness). Prefer the best and most discussed work over volume.

## Journals and sources to scan

Journals: Journal of Applied Philosophy, Ethics, Philosophy & Public Affairs, Journal of Moral Philosophy, Utilitas, Philosophical Studies, Ethical Theory and Moral Practice, Journal of Agricultural and Environmental Ethics, Environmental Ethics, Ethics, Policy & Environment, Animal Sentience, Between the Species, Journal of Animal Ethics, Politics and Animals, Philosophy & Technology, AI and Ethics, Mind & Language, Humanimalia, Society & Animals, Religions, Journal of Hindu Studies, Journal of Dharma Studies, South Asia: Journal of South Asian Studies, Journal of Consciousness Studies, Neuroscience of Consciousness, Noûs, Philosophers’ Imprint, Philosophy and Phenomenological Research, Ergo, Economics & Philosophy, Oxford Studies in Metaethics, Journal of Ethics and Social Philosophy.

Other sources: PhilPapers (Animal Ethics; Moral Status of Animals; Population Ethics; Moral Relativism; Consciousness), PhilArchive new submissions, Global Priorities Institute and Forethought working papers, the Wild Animal Initiative research page, Rethink Priorities reports, NYU Center for Mind, Ethics, and Policy, Sentience Institute (its research reports, papers and blog, especially on digital minds, moral spillover and moral circle expansion), the Indian Animal Studies Collective (indiananimalstudiescollective.com: events, talks, podcast, calls for papers and members' publications), the PHAIR conference (all accepted papers and talks, every edition), Center for Reducing Suffering, Center on Long-Term Risk.

Blogs and long-form writing (kind `post`; only substantive, argument-driven pieces): EA Forum (animal welfare, s-risks and moral philosophy posts with high karma), PEA Soup, Daily Nous (news only when it is a notable paper, book or debate), Richard Yetter Chappell’s Good Thoughts, Eric Schwitzgebel’s The Splintered Mind, Aeon and Psyche essays, and the blogs of the research centres above.
