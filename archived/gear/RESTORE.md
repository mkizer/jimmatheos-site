# Restoring the Gear Section

The **Gear** (`/gear`) section—including its page, components, content data, and image assets—was archived here on **December 25, 2026** so it is excluded from builds and navigation until needed again.

---

## 1. File Mapping (Move Back to `src/`)

Every file in `archived/gear/` mirrors its original location inside `src/`:

| Archived Location                                         | Restore To                                   |
| --------------------------------------------------------- | -------------------------------------------- |
| `archived/gear/pages/gear.astro`                          | `src/pages/gear.astro`                       |
| `archived/gear/components/gear/` (all 3 `.astro` files)   | `src/components/gear/`                       |
| `archived/gear/content/gear.json`                         | `src/content/gear.json`                      |
| `archived/gear/assets/images/guitars/` (entire directory) | `src/assets/images/guitars/`                 |
| `archived/gear/assets/images/mesa_boogie_mk_iv.jpg`       | `src/assets/images/mesa_boogie_mk_iv.jpg`    |
| `archived/gear/assets/images/line_6_pod_kemper.jpg`       | `src/assets/images/line_6_pod_kemper.jpg`    |
| `archived/gear/assets/images/diamond_pedals.jpg`          | `src/assets/images/diamond_pedals.jpg`       |
| `archived/gear/assets/images/jim_guitargeek_2012.jpg`     | `src/assets/images/jim_guitargeek_2012.jpg`  |
| `archived/gear/assets/images/jim_guitarworld_2012.jpg`    | `src/assets/images/jim_guitarworld_2012.jpg` |

Quick PowerShell restore from the repository root:

```powershell
Move-Item "archived/gear/pages/gear.astro" "src/pages/gear.astro"
New-Item -ItemType Directory -Force -Path "src/components/gear" | Out-Null
Move-Item "archived/gear/components/gear/*" "src/components/gear/"
Move-Item "archived/gear/content/gear.json" "src/content/gear.json"
Move-Item "archived/gear/assets/images/guitars" "src/assets/images/guitars"
Move-Item "archived/gear/assets/images/*.jpg" "src/assets/images/"
```

---

## 2. Re-enable the Content Collection (`src/content.config.ts`)

1. Re-add `GearStatusEnum` near the top (after `BandEnum`):

```ts
export const GearStatusEnum = z.enum(['current', 'past']);
```

2. Re-add `gearCollection` before `export const collections`:

```ts
const gearCollection = defineCollection({
  loader: file('src/content/gear.json'),
  schema: ({ image }) =>
    z.object({
      id: z.string(),
      title: z.string().min(1),
      status: GearStatusEnum,
      caption: z.string().min(1),
      image: image(),
      details: z.string().optional(),
      order: z.number().int().default(99),
    }),
});
```

3. Register `gear: gearCollection` in `export const collections`:

```ts
export const collections = {
  post: postCollection,
  discography: discographyCollection,
  gear: gearCollection,
};
```

---

## 3. Re-add Navigation Links (`src/navigation.ts`)

1. In `headerData.links` (between `Discography` and `Videos`):

```ts
    {
      text: 'Gear',
      href: getPermalink('/gear'),
    },
```

2. In `footerData.links` under `Navigation`:

```ts
        { text: 'Gear', href: getPermalink('/gear') },
```

---

## 4. Re-add Homepage Links & Teaser (`src/pages/index.astro`)

1. **(Optional)** Update the hero intro copy back to include gear:

```astro
<p class="mt-6 text-base text-neutral-700 dark:text-neutral-300 leading-relaxed max-w-xl mx-auto md:mx-0">
  Welcome to the central home for all of Jim Matheos's musical endeavors. Explore four decades of discography, studio
  equipment and guitar archives, and unified news from across every active project.
</p>
```

2. Re-add the **Explore Gear** button between `View Discography` and `Latest News`:

```astro
<Button variant="secondary" href="/gear" class="rounded-full px-6 py-2.5 font-semibold text-sm"> Explore Gear </Button>
```

3. **(Optional)** Re-add the **Gear & Rig Teaser** section before `<style>` at the bottom of `src/pages/index.astro`:

```astro
<!-- Gear & Rig Teaser ***************** -->
<section class="py-16 sm:py-20 border-t border-neutral-200 dark:border-neutral-800/80 max-w-6xl mx-auto px-4 sm:px-6">
  <div
    class="rounded-3xl border border-neutral-300 dark:border-neutral-800 bg-white/80 dark:bg-neutral-900/30 p-8 sm:p-12 backdrop-blur-sm flex flex-col md:flex-row items-center justify-between gap-8 shadow-sm"
  >
    <div class="max-w-xl">
      <span class="text-xs font-semibold uppercase tracking-wider text-neutral-500 dark:text-neutral-400"
        >Equipment Archive</span
      >
      <h2 class="text-3xl font-bold tracking-tight text-neutral-900 dark:text-white mt-1">The Sound & Rig</h2>
      <p class="mt-3 text-sm text-neutral-700 dark:text-neutral-300 leading-relaxed">
        From the 1991 Mesa Boogie MK IV that shaped every Fates Warning record to custom PRS and Godin instruments, rack
        processors, and detailed touring rig diagrams.
      </p>
    </div>
    <div class="shrink-0 flex flex-wrap gap-3">
      <Button variant="primary" href="/gear" class="rounded-full px-6 py-2.5 font-semibold text-sm">
        Explore Gear & Rig
      </Button>
    </div>
  </div>
</section>
```

---

## 5. Verify Restoration

Run the full check and production build after restoring:

```powershell
npm run fix
npm run check
npm run build
```

Then delete the empty `archived/gear/` directory (and `archived/` if nothing else is archived) once verified.
