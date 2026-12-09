
<script>
export default {
	props: {
		project: {
			type: Object,
			required: true,
		},
	},

	emits: ['view-full'],

	methods: {
		viewFull() {
			this.$emit('view-full', this.project);
		},
	},
};
</script>

<template>
	<div class="group rounded-xl overflow-hidden shadow-md hover:shadow-xl transition-all duration-300 bg-white dark:bg-ternary-dark border border-gray-100 dark:border-secondary-dark">

		<!-- Image -->
		<div class="relative overflow-hidden h-56 bg-gray-100 dark:bg-gray-800">

			<img
				:src="project.img"
				:alt="project.title"
				class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
			/>

			<div class="absolute inset-0 bg-black/0 group-hover:bg-black/40 transition-all duration-300 flex items-center justify-center">

				<button
					@click="viewFull"
					class="opacity-0 group-hover:opacity-100 translate-y-3 group-hover:translate-y-0 transition-all duration-300 bg-white text-gray-900 px-5 py-3 rounded-lg text-sm font-semibold shadow-lg hover:bg-green-600 hover:text-white"
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="inline w-4 h-4 mr-2" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
						<path d="M15 3h6v6"/>
						<path d="M9 21H3v-6"/>
						<path d="M21 3l-7 7"/>
						<path d="M3 21l7-7"/>
					</svg>
					View Full
				</button>

			</div>

		</div>

		<!-- Content -->
		<div class="p-5">

			<div class="flex items-center justify-between mb-3">
				<span class="text-xs font-semibold text-green-700 dark:text-green-400 uppercase tracking-wider">
					{{ project.category }}
				</span>

				<span class="text-xs text-gray-400">
					{{ project.stack }}
				</span>
			</div>

			<h3 class="text-lg font-bold text-gray-900 dark:text-white mb-3">
				{{ project.title }}
			</h3>

			<p class="text-sm text-gray-600 dark:text-gray-300 leading-6 line-clamp-3">
				{{ project.description }}
			</p>

			<button
				@click="viewFull"
				class="mt-5 w-full py-2.5 rounded-lg border border-green-700 text-green-700 dark:text-green-400 dark:border-green-500 text-sm font-semibold hover:bg-green-700 hover:text-white transition-colors"
			>
				View Full Details
			</button>

		</div>

	</div>
</template>
