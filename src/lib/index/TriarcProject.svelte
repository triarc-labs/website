<script lang="ts">
  import Container from '$lib/components/Container.svelte'
  import FooterNoContact from '$lib/components/FooterNoContact.svelte'
  import Icon from '$lib/components/Icon.svelte'
  import Breadcrumbs from '$lib/components/Breadcrumbs.svelte'
  import type { TriarcProjectDetailContent } from '$lib/components/TypeDefinitions'

  export let project: TriarcProjectDetailContent
  /** Canonical breadcrumb trail; emits the page's BreadcrumbList JSON-LD. */
  export let breadcrumbs: { name: string; href: string }[] | undefined = undefined

  // Automatic hyphenation splits compounds at any syllable ("Spesenma-nagement"). Titles with such a
  // compound get a soft hyphen at the word joint ("Spesen-management") and `hyphens-manual`, because
  // browsers would otherwise still consider the automatic break points. Below 320px "management" no
  // longer fits on one line, so automatic hyphenation takes over there instead of a hard break.
  $: hyphenatedTitle = project.title.replace(/(\p{Ll})(management)/gu, '$1\u00AD$2')
  $: titleHyphens = hyphenatedTitle.includes('\u00AD') ? 'hyphens-auto min-[320px]:hyphens-manual' : 'hyphens-auto'
</script>

<div class="relative h-full {`gradient-${project.gradient}`} ">
  <Container>
    {#if breadcrumbs}
      <div class="relative z-20 -mb-4 pt-10 md:pt-12 lg:-mb-24">
        <Breadcrumbs items={breadcrumbs} emitJsonLd />
      </div>
    {/if}
    <div class="flex flex-col lg:flex-row gap-y-2 gap-x-6 bg-transparent py-8 mt-12 lg:mt-32 mb-36">
      <div
        class="w-[112px] max-w-fit flex flex-wrap content-start justify-start gap-2 flex-grow-0 lg:w-24 lg:max-w-none lg:flex-shrink-0 lg:justify-end lg:mt-1"
      >
        {#each project.icons as icon}
          <Icon size="medium" color={icon.iconColor} src={icon.iconSource} class="lg:w-11 lg:h-11 category-icon" />
        {/each}
      </div>
      <!-- The title uses the full column width. The lead matches the body text below: `max-w-prose` is
           ch-based and scales with font size, so the cap sits on a `text-base` wrapper (the body's
           font size) instead of on the larger lead text itself. The wider
           2xl cap mirrors `.prose-custom` in app.postcss. -->
      <div class="flex flex-col w-full">
        <div
          class="max-w-full {titleHyphens} break-words text-4xl leading-tight md:text-5xl md:leading-tight text-white font-bold text-balance pb-4"
        >
          {hyphenatedTitle}
        </div>
        <div class="text-base max-w-prose 2xl:max-w-[75ch]">
          <div class="hyphens-auto break-words text-lg text-white pb-4">
            {project.description}
          </div>
        </div>
      </div>
      <!-- Mirrors the icon column (+ gap) on the right so the title keeps the same distance to
           the screen edge on both sides. Auto-matches if the icon column width changes. -->
      <div class="hidden lg:block lg:w-24 lg:flex-shrink-0" aria-hidden="true"></div>
    </div>
  </Container>
</div>
<div>
  <Container>
    <!-- Fallback if no secondary image is defined -->
    <div class="prose-custom max-w-none lg:pt-12 pb-20">
      <!-- eslint-disable-next-line svelte/no-at-html-tags -- HTML-Content is static -->
      {@html project.htmlContent}
    </div>
  </Container>
</div>
<FooterNoContact />

<style>
  .gradient-green-blue {
    @apply bg-gradient-to-tr from-green-triarc-blended  to-blue-triarc-blended;
  }

  .gradient-blue-red {
    @apply bg-gradient-to-tr from-blue-triarc-blended to-red-triarc-blended;
  }

  .gradient-red-green {
    @apply bg-gradient-to-tr from-red-triarc-blended to-green-triarc-blended;
  }

  .gradient-green-red {
    @apply bg-gradient-to-tr from-green-triarc-blended to-red-triarc-blended;
  }

  .gradient-red-blue {
    @apply bg-gradient-to-tr from-red-triarc-blended to-blue-triarc-blended;
  }

  /*.icon-grid > :global(.category-icon:nth-child(odd):nth-child(n + 3)) {*/
  /*  grid-column-start: 2;*/
  /*}*/

  /*.icon-grid > :global(.category-icon:nth-child(even):nth-child(n + 4)) {*/
  /*  grid-column-start: 1;*/
  /*}*/
</style>
