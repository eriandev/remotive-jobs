<script lang="ts">
  import { BASE_URL } from '@/shared/consts'

  interface Props {
    loading: boolean
    action: () => Promise<void>
  }

  let { action, loading }: Props = $props()
</script>

<footer class="grid w-full justify-items-center gap-y-2">
  {#if loading}
    <img alt="Doge" width="64" height="64" src="{BASE_URL}/doge.webp" class="w-16" />
    <span class="font-poppins">Loading more jobs...</span>
  {:else}
    <button class="btn w-max outline" onclick={action}>Load more jobs</button>
  {/if}
</footer>
