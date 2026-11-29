---
title: "Image Optimization in Astro: astro:assets, Sharp, and Modern Formats"
description: "How to use astro:assets, Sharp, and the Image component to convert to WebP/AVIF and serve responsive images without sacrificing Largest Contentful Paint."
cardDescription: "astro:assets and Sharp pipeline: automated WebP/AVIF conversion and responsive images to maximize your LCP."
pubDate: "2026-11-30"
updatedDate: "2026-11-30"
heroImage: "/blog/ottimizzazione-immagini-astro-assets-sharp-webp-avif-lcp-italia.webp"
imageAlt: "Diagram of the astro:assets and Sharp pipeline converting one image into responsive WebP and AVIF variants to improve LCP."
imageTitle: "Image Optimization in Astro: Sharp, WebP, and AVIF"
imageCaption: "Automatic WebP and AVIF conversion, responsive sizing, and loading priority to protect LCP and CLS."
tags: ["sviluppo-astro-performance", "seo-tecnica", "case-study"]
lang: "en"
alternateSlug: "ottimizzazione-immagini-astro-assets-sharp-webp-avif-lcp"
faqs:
  - question: "What is the difference between src/assets/ and public/ in Astro?"
    answer: "Files in public/ are copied as-is, without optimization. Images imported from src/assets/ go through astro:assets and Sharp instead: they are resized, converted (to WebP by default), and get computed width and height attributes that prevent Cumulative Layout Shift."
  - question: "How do you protect LCP and CLS with images in Astro?"
    answer: "For CLS, import the image from src/assets/ so Astro injects width and height. For LCP, use the priority prop on the above-the-fold image: it sets loading eager, decoding sync, and fetchpriority high. Every other image stays lazy, which is the default."
  - question: "Do you optimize images for business websites and e-commerce stores built in Astro?"
    answer: "Yes. Operating from Civitanova Marche, Italy, I set up the astro:assets pipeline with Sharp, responsive images, and hero loading priority on business and e-commerce sites built in Astro, verifying LCP and CLS on the real build, including images served from a headless CMS."
---

Images are among the heaviest resources on a web page. You can write the cleanest JavaScript in the world and deploy your HTML across a global Edge network, but if you load a raw 4 MB photograph straight from a camera into your hero section, your **Largest Contentful Paint (LCP)** will plummet and mobile users will bounce before reading a single headline.

One of the reasons I choose **Astro** for client projects is its built-in asset pipeline: the `astro:assets` module. In traditional workflows the developer (or worse, the client inside a CMS) has to remember to compress and resize every single photo before uploading it. Astro automates the whole process at build time, powered by **Sharp**, a fast Node.js library built on libvips.

**In short:** import images from `src/assets/` and use the `Image` component from `astro:assets`. Astro resizes and converts them with Sharp at build time (to WebP by default), computes `width` and `height` to avoid CLS, and, with the `priority` prop, protects the LCP of your above-the-fold image. At the end you'll also find real numbers from this very site, including the places where I don't yet apply what I recommend.

## `src/assets/` vs `public/`: The Golden Rule
The first mistake I see in many Astro codebases is storing images inside the `public/` folder. Anything placed there is copied as-is into the final build output, bypassing every optimization step.

To trigger the pipeline, images must live in `src/assets/` and be imported. When you import an image, Astro reads its true metadata at build time, computes its exact aspect ratio, and automatically injects `width` and `height` attributes into the rendered HTML tag. The browser reserves the space before the download starts and **Cumulative Layout Shift (CLS)** stays under control. In Content Collections you get the same result by declaring the field in your schema with the `image()` helper instead of a plain string.

`public/` is not wrong in absolute terms: it is the right place for anything that needs a stable URL and should not be processed, such as favicons, `robots.txt`, or Open Graph images. It is wrong for images that appear in the page content.

## The `Image` Component and WebP/AVIF Conversion
Under the hood, Astro uses **Sharp** to resize files and convert them into next-generation formats. If you don't specify anything, the output format is **WebP**. With the `Image` component you can pick another format and the quality with a few props:

```astro
---
import { Image } from 'astro:assets';
import productPhoto from '../assets/industrial-machinery.jpg';
---

<Image
  src={productPhoto}
  alt="Close-up of industrial machinery in operation"
  format="avif"
  quality={80}
  width={800}
/>
```

The alternative text is not optional: if `alt` is missing, Astro stops the build with an error. A nice nudge for [web accessibility](/en/blog/accessible-web-development-a11y-standards/), which often starts with small constraints like this one.

As an order of magnitude, WebP is on average 25-35% lighter than JPEG at equivalent perceived quality and AVIF up to 50% lighter. These are averages, not guarantees: on my own site I have a counterexample, which you'll find below. AVIF also has a cost: it is slower to encode, so it lengthens build times when you have many images.

## Responsive Images: `widths`, `sizes`, and `Picture`
Serving a 1600-pixel-wide image to a smartphone that is 390 pixels wide forces the user to download four times more pixels than the display can physically render.

To solve this, `astro:assets` generates multiple variants of the same image through the `widths` and `sizes` props. When you want to combine several modern formats with an automatic fallback for older browsers, use the `Picture` component:

```astro
---
import { Picture } from 'astro:assets';
import teamBanner from '../assets/office-team.jpg';
---

<Picture
  src={teamBanner}
  alt="Engineering team working at the office"
  formats={['avif', 'webp']}
  widths={[400, 800, 1200]}
  sizes="(max-width: 640px) 400px, (max-width: 1024px) 800px, 1200px"
/>
```

During the build Astro generates every variant and outputs a semantic `<picture>` element with `srcset`: the browser independently picks the lightest supported format and the resolution that fits the viewport. In recent versions of Astro (on this site, version 7) you can also set `layout="constrained"` on a single component, or `image.layout` in `astro.config.mjs`, and let Astro generate `srcset` and `sizes` for you.

## Protecting LCP: Never Use `loading="lazy"` on Your Hero Image
By default, `Image` and `Picture` apply `loading="lazy"` and `decoding="async"`. That is the ideal setting for everything below the fold, because it consumes no bandwidth until the user scrolls.

However, leaving `loading="lazy"` on the main image visible at load time, which in most layouts is exactly the LCP element Google measures, is one of the most damaging performance mistakes. The browser waits for layout calculation before starting the download of the most prominent visual on the screen, delaying rendering by hundreds of milliseconds: the same reasoning I apply to [Critical CSS and render-blocking resources](/en/blog/critical-css-render-blocking-first-paint-astro-performance/) and to [advanced lazy loading](/en/blog/advanced-lazy-loading-astro-core-web-vitals-italy/).

For the hero image the prop to use is `priority`: it sets `loading="eager"`, `decoding="sync"`, and `fetchpriority="high"` in one go.

```astro
---
import { Image } from 'astro:assets';
import heroCover from '../assets/hero-cover.jpg';
---

<Image
  src={heroCover}
  alt="Overview of the digital platform"
  width={1400}
  priority
/>
```

With `loading="eager"` and `fetchpriority="high"` we tell the browser to download the asset at the highest priority, right alongside critical CSS. The lazy default has bitten me too: the logo in my header, which sits above the fold, had to be forced to `loading="eager"`.

## Remote Images: Authorizing Domains
When media comes from a headless CMS or an external cloud bucket, Astro does not optimize arbitrary remote images, to prevent abuse or unexpected build overhead. You only need to authorize trusted domains in `astro.config.mjs`, using `domains` or `remotePatterns` when you need to restrict protocol and path:

```javascript
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: {
    domains: ['cdn.yourdomain.com', 'images.unsplash.com'],
  },
});
```

Once a domain is authorized, external images passed to `Image` are fetched, processed by Sharp, and served locally in modern formats. Remote images need explicit `width` and `height`, or the `inferSize` prop to have Astro detect them.

## How I Apply It on This Site (and Where I Still Don't)
Before recommending anything, I check what I do myself. Here is the real state of this site, measured on the production build:

* **Profile photo on the homepage.** The source is a JPEG of about 301 KB in `src/assets/`. The `Image` component uses `quality={80}`, `widths={[192, 256, 384, 512]}`, and `sizes`: Astro generates four WebP variants of about 10, 18, 40, and 75 KB and the browser picks the one that fits the screen.
* **The format counterexample.** The same shot converted to WebP at full size (1152×1201 px), at quality 80, weighs about 316 KB: more than the original JPEG. The real gain doesn't come from the format but from resizing.
* **A mistake of mine.** Until recently the avatar in the author box, which appears at the end of every article, was an `Image` without `widths` or `sizes`: it served a single WebP of about 370 KB for a circle that is 96 or 112 px wide. Being lazy and below the fold it never touched LCP, but it wasted bandwidth. It now has responsive variants.
* **The article hero images.** They are ready-made WebP files in `public/blog/`, up to about 170 KB each. On the article page the hero has `loading="eager"`, `fetchpriority="high"`, and explicit `width`/`height`, so LCP and CLS are protected. What stays outside the pipeline are responsive variants and AVIF: in the blog listing cards the same 1200 px image is shown in a much smaller box. A side benefit is the stable URL, reused as the Open Graph image.

Moving the hero images to `src/assets/` with `image()` in the schema is the biggest improvement margin I see on this site: it means moving the files and updating every article, but it would bring responsive variants and modern formats to every page.

## Conclusion
Automating image optimization at the architectural level frees clients from the technical burden of managing file weights and resolutions, and keeps every newly published article or product page at healthy Core Web Vitals over time, with a direct effect on [speed and sales](/en/blog/website-loading-speed-impact-ecommerce-sales/). The advice only counts if you verify it though: measure the real build, as I explain in my [2026 Core Web Vitals guide](/en/blog/technical-seo-core-web-vitals-optimization-2026/), and fix whatever you overlooked on your own site too.
