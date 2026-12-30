<script setup lang="ts">
import Icon from './Icon.vue'
import Tooltip from './Tooltip.vue'
import { focusRing } from './styles'

/**
 * Info icon with an explanation on hover, keyboard focus or tap, instead of a line of text. Next to a label or title, never
 * inside a `<label>` or `<button>` (it is a button). Errors and states stay visible text. Slot = rich content.
 */
withDefaults(
	defineProps<{ text?: string; label?: string; size?: number; placement?: 'top' | 'bottom' | 'left' | 'right' }>(),
	{ text: undefined, label: 'Info', size: 16, placement: 'bottom' },
)
</script>

<template>
	<Tooltip
		:placement="placement"
		:delay="0"
		class="shrink-0"
	>
		<button
			type="button"
			:aria-label="label"
			:class="[
				'inline-flex cursor-help! rounded-pill border-none bg-transparent p-2 text-gray-500 transition-colors hover:text-accent-dark',
				focusRing,
			]"
			data-testid="info-tip"
		>
			<Icon
				name="info"
				:size="size"
			/>
		</button>
		<template #content>
			<slot>{{ text }}</slot>
		</template>
	</Tooltip>
</template>
