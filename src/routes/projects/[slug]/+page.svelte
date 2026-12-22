<script lang="ts">
  import type { PageData } from './$types'
  import { page } from '$app/stores'
  import TriarcProject from '$lib/index/TriarcProject.svelte'
  import MetaHead from '$lib/components/MetaHead.svelte'
  import type { TriarcPageMetadata } from '$lib/components/TypeDefinitions'

  export let data: PageData

  // Editors may put soft hyphens into a Ghost title to control where it breaks. Keep them out of
  // metadata and breadcrumbs.
  $: plainTitle = data.project.title.replace(/\u00AD/g, '')

  $: metadata = {
    title: `${plainTitle} – Projekt – triarc laboratories`,
    metaTitle: `${plainTitle} | Projekt | triarc labs`,
    description: data.project.description,
  } satisfies TriarcPageMetadata
</script>

<MetaHead pageMetadata={metadata}></MetaHead>

<TriarcProject
  project={data.project}
  breadcrumbs={[
    { name: 'Home', href: '/' },
    ...(data.pillar ? [data.pillar] : []),
    { name: plainTitle, href: `/projects/${$page.params.slug}` },
  ]}
></TriarcProject>
