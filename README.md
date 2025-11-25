# client-debugger
<template>
		<!-- Debug Panel -->
		<div class="bg-gray-100 border border-gray-300 rounded-lg overflow-hidden">
			<button
				@click="showDebug = !showDebug"
				class="w-full px-4 py-2 bg-gray-200 hover:bg-gray-300 text-left font-semibold text-sm flex items-center justify-between"
			>
				<span>🐛 Debug: Form Data</span>
				<span class="text-xs">{{ showDebug ? '▼' : '▶' }}</span>
			</button>
			<div v-if="showDebug" class="p-4 bg-white max-h-[600px] overflow-auto">
				<pre class="font-mono whitespace-pre-wrap break-words">{{ formattedForm }}</pre>
			</div>
		</div>
</template>template>
<script setup lang="ts">
  // Debug Panel
const showDebug = ref(false)
const formattedForm = computed(() => {
	return JSON.stringify(form.value, null, 2)
})
</script>
