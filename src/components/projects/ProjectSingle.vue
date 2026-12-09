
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
	<article class="group h-full flex flex-col overflow-hidden rounded-xl border border-gray-200 dark:border-secondary-dark bg-white dark:bg-ternary-dark shadow-sm hover:shadow-xl transition-all duration-300">

		<!-- Project Image -->
		<div class="relative aspect-[16/10] overflow-hidden bg-gray-100 dark:bg-gray-800">
			<img
				:src="project.img"
				:alt="project.title"
				class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
			/>

			<div class="absolute top-3 left-3">
				<span class="px-3 py-1 rounded-full text-xs font-semibold bg-green-700 text-white shadow">
					{{ project.category }}
				</span>
			</div>
		</div>

		<!-- Project Content -->
		<div class="flex flex-col flex-1 p-5">

			<div>
				<h3 class="text-lg font-bold text-gray-900 dark:text-white line-clamp-2">
					{{ project.title }}
				</h3>

				<p class="mt-3 text-sm leading-6 text-gray-600 dark:text-gray-300 line-clamp-3">
					{{ project.description }}
				</p>
			</div>

			<!-- Technology -->
			<div
				v-if="project.stack"
				class="mt-4"
			>
				<span class="text-xs text-gray-500 dark:text-gray-400">
					Technology
				</span>

				<p class="text-sm font-medium text-gray-800 dark:text-gray-200 mt-1 line-clamp-1">
					{{ project.stack }}
				</p>
			</div>

			<!-- Footer: tombol selalu sejajar -->
			<div class="mt-auto pt-5">
				<button
					@click="viewFull"
					class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-green-700 hover:bg-green-800 text-white text-sm font-semibold transition duration-200"
				>
					View Details
					<svg
						xmlns="http://www.w3.org/2000/svg"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						class="w-4 h-4"
					>
						<path d="M5 12h14M12 5l7 7-7 7"/>
					</svg>
				</button>
			</div>

		</div>
	</article>
</template>
