<script lang="ts">
  import { getRelativeDate } from '@/shared/utils'

  interface Props {
    publicationDate: string
  }

  const { publicationDate }: Props = $props()
</script>

<div class="hidden sm:block sm:font-poppins sm:text-sm sm:font-light">
  <span>{getRelativeDate(publicationDate)}</span>
</div>
