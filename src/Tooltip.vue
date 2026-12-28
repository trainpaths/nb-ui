<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, useId } from 'vue'

/**
 * Short hint on hover / keyboard focus of the wrapped element (which gets `aria-describedby`). Sits in the browser's top
 * layer (`popover`), so no `overflow: hidden` ancestor or modal clips it. Without room it opens on the opposite side.
 * Not for essential info: on touch it only shows for elements that take a tap.
 */
const props = withDefaults(
	defineProps<{ text?: string; placement?: 'top' | 'bottom' | 'left' | 'right'; delay?: number }>(),
	{ text: undefined, placement: 'top', delay: 300 },
)

const GAP = 6
const OPPOSITE = { top: 'bottom', bottom: 'top', left: 'right', right: 'left' } as const

const root = ref<HTMLElement | null>(null)
const tip = ref<HTMLElement | null>(null)
const position = ref({ left: '0px', top: '0px' })
const tipId = `tip-${useId()}`
let open = false
let timer: ReturnType<typeof setTimeout> | undefined

function place() {
	if (!root.value || !tip.value) return
	const el = root.value.getBoundingClientRect()
	const { width, height } = tip.value.getBoundingClientRect()
	const { innerWidth, innerHeight } = window

	const { placement } = props
	const room = { top: el.top, bottom: innerHeight - el.bottom, left: el.left, right: innerWidth - el.right }
	const needed = (placement === 'top' || placement === 'bottom' ? height : width) + 2 * GAP
	const flip = room[placement] < needed && room[OPPOSITE[placement]] >= needed

	const x = el.left + (el.width - width) / 2
	const y = el.top + (el.height - height) / 2
	const [left, top] = {
		top: [x, el.top - GAP - height] as const,
		bottom: [x, el.bottom + GAP] as const,
		left: [el.left - GAP - width, y] as const,
		right: [el.right + GAP, y] as const,
	}[flip ? OPPOSITE[placement] : placement]
	const inside = (at: number, size: number, max: number) => `${Math.max(GAP, Math.min(at, max - size - GAP))}px`
	position.value = { left: inside(left, width, innerWidth), top: inside(top, height, innerHeight) }
}

function show() {
	clearTimeout(timer)
	if (open) return
	timer = setTimeout(() => {
		open = true
		tip.value?.showPopover?.()
		place()
		document.addEventListener('keydown', onKeydown, true)
		document.addEventListener('pointerdown', onPointerdown, true)
		// follow, not close: tabbing to an element out of view scrolls
		window.addEventListener('scroll', place, true)
		window.addEventListener('resize', place)
	}, props.delay)
}

function hide() {
	clearTimeout(timer)
	if (!open) return
	open = false
	tip.value?.hidePopover?.()
	document.removeEventListener('keydown', onKeydown, true)
	document.removeEventListener('pointerdown', onPointerdown, true)
	window.removeEventListener('scroll', place, true)
	window.removeEventListener('resize', place)
}

// time to cross the gap to the tip
function hideSoon() {
	clearTimeout(timer)
	timer = setTimeout(hide, 100)
}

// closes only the tip, not the modal around it
function onKeydown(e: KeyboardEvent) {
	if (e.key !== 'Escape') return
	e.stopPropagation()
	hide()
}

function onPointerdown(e: PointerEvent) {
	if (!root.value?.contains(e.target as Node)) hide()
}

// keep ids already on the child (e.g. a FormField hint)
function describe(add: boolean) {
	const el = root.value?.firstElementChild
	if (!el) return
	const ids = (el.getAttribute('aria-describedby') ?? '').split(' ').filter((id) => id && id !== tipId)
	if (add) ids.push(tipId)
	if (ids.length) el.setAttribute('aria-describedby', ids.join(' '))
	else el.removeAttribute('aria-describedby')
}

onMounted(() => describe(true))
onBeforeUnmount(() => {
	hide()
	describe(false)
})
</script>

<template>
	<span
		ref="root"
		class="inline-flex"
		@mouseenter="show"
		@mouseleave="hideSoon"
		@focusin="show"
		@focusout="hide"
	>
		<slot />
		<!-- no display class: would beat the browser's `display: none` of a closed popover -->
		<span
			:id="tipId"
			ref="tip"
			popover="manual"
			role="tooltip"
			class="fixed inset-auto m-0 w-max max-w-240 rounded-sm border-none bg-black px-8 py-4 text-left font-sans text-xs font-normal tracking-normal whitespace-normal text-white normal-case shadow-md transition-opacity duration-100 motion-reduce:transition-none starting:open:opacity-0"
			:style="position"
		>
			<slot name="content">{{ text }}</slot>
		</span>
	</span>
</template>
