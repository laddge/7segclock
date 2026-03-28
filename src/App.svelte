<script lang="ts">
  import { onMount } from 'svelte'
  import { format } from 'date-fns'
  import Sevenseg from './lib/7seg.svelte'

  let now = $state(new Date())

  onMount(() => {
    setInterval(() => {
      now = new Date()
    }, 100)
  })
</script>

<div class="flex">
  <Sevenseg d={+format(now, 'H').slice(-2, -1) || 0b1010} />
  <Sevenseg d={+format(now, 'H').slice(-1) | 0b10000} />
  <Sevenseg d={+format(now, 'mm').slice(-2, -1) | 0b10000} rotate />
  <Sevenseg d={+format(now, 'mm').slice(-1) | 0b10000} />
  <Sevenseg d={+format(now, 'ss').slice(-2, -1) | 0b10000} rotate />
  <Sevenseg d={+format(now, 'ss').slice(-1)} rotate />
</div>
