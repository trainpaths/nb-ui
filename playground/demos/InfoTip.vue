<script setup lang="ts">
import { InfoTip } from '../../index'
import Variant from '../Variant.vue'
</script>

<template>
	<Variant label="next to a title / rich content">
		<span class="inline-flex items-center gap-4 text-sm">
			Backups <InfoTip text="Older automatic backups are deleted; manual ones are kept." />
		</span>
		<span class="inline-flex items-center gap-4 text-sm">
			Slug <InfoTip>Reachable at <span class="font-mono">/about</span></InfoTip>
		</span>
	</Variant>
</template>
