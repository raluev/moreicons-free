# MORE Icons

1338 free SVG icons in **Outline** and **Solid**, on one 24×24 grid. Use them as React components or as plain SVG files.

Browse, search and copy every icon on **[moreicons.vercel.app](https://moreicons.vercel.app?utm_source=github)**.

![MORE Icons preview](https://raw.githubusercontent.com/raluev/moreicons-free/main/preview.png)

## Install

```bash
npm install moreicons
```

## React

```jsx
import { IconHeart, IconHeartSolid } from "moreicons";

export function Like({ liked }) {
  return liked ? <IconHeartSolid size={20} /> : <IconHeart size={20} strokeWidth={2} />;
}
```

Every icon has two components: `Icon<Name>` (Outline) and `Icon<Name>Solid`. The package is tree-shakeable, so only the icons you import end up in your bundle.

| Prop | Default | |
|---|---|---|
| `size` | `24` | width and height |
| `color` | `currentColor` | inherits the text color by default |
| `strokeWidth` | `1.5` | outline icons only |
| `title` | none | sets `role="img"` and `aria-label`; without it the icon is `aria-hidden` |

Any other prop (`className`, `style`, `onClick` …) is passed to the `<svg>`.

## Plain SVG

The files are in `svg/outline/` and `svg/solid/`, for example `moreicons/svg/outline/home.svg`. They use `currentColor` and have no fixed size.

## shadcn/ui

Add a single icon as a component to your project:

```bash
npx shadcn@latest add https://moreicons.vercel.app/r/heart.json
```

## Figma

Grab the icons straight from the website: every icon page has *Copy SVG*, which pastes into Figma as an editable vector.

## More styles

The website shows every icon in six styles. Outline and Solid are free and in this package. **MORE Icons Pro** adds Two-Tone, Duotone, Rounded and Sharp for every icon, plus 10,000+ Solar icons, for a one-time payment: [moreicons.vercel.app/pro](https://moreicons.vercel.app/pro?utm_source=github).

## License

MIT. The icons are based on [Tabler Icons](https://tabler.io/icons) by Paweł Kuna (MIT). Free for personal and commercial use, no attribution required in your product.
