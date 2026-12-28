<script setup lang="ts">
import { FormField, Input } from '../../index'
import Variant from '../Variant.vue'
</script>

<template>
	<Variant label="label / hint / error / required">
		<div class="w-280">
			<FormField label="Email" hint="We never share it." required>
				<Input type="email" />
			</FormField>
		</div>
		<div class="w-280">
			<FormField label="Password" error="At least 8 characters.">
				<Input type="password" invalid />
			</FormField>
		</div>
	</Variant>
	<Variant label="info / aside slot">
		<div class="w-280">
			<FormField label="Meta title" info="Shown in the browser tab and in search results.">
				<Input model-value="Home" />
				<template #aside>4/70</template>
			</FormField>
		</div>
	</Variant>
</template>
