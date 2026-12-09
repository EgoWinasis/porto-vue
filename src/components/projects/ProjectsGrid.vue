
<script>
import feather from 'feather-icons';
import ProjectsFilter from './ProjectsFilter.vue';
import ProjectSingle from './ProjectSingle.vue';
import projects from '../../data/projects';

export default {
	components: { ProjectSingle, ProjectsFilter },

	data() {
		return {
			projects,
			projectsHeading: 'Projects Portfolio',
			selectedCategory: '',
			searchProject: '',
			selectedProject: null,
		};
	},

	computed: {
		totalProjects() {
			return this.projects.length;
		},

		categoryCounts() {
			return this.projects.reduce((counts, item) => {
				const category = item.category;
				counts[category] = (counts[category] || 0) + 1;
				return counts;
			}, {});
		},

		filteredProjects() {
			let result = this.projects;

			if (this.selectedCategory) {
				result = result.filter((item) => {
					const category =
						item.category.charAt(0).toUpperCase() +
						item.category.slice(1);

					return category.includes(this.selectedCategory);
				});
			}

			if (this.searchProject.trim()) {
				const search = this.searchProject.toLowerCase();

				result = result.filter((item) =>
					item.title.toLowerCase().includes(search)
				);
			}

			return result;
		},
	},

	methods: {
		openProject(project) {
			this.selectedProject = project;
			document.body.style.overflow = 'hidden';
		},

		closeProject() {
			this.selectedProject = null;
			document.body.style.overflow = '';
		},

		handleKeydown(event) {
			if (event.key === 'Escape') {
				this.closeProject();
			}
		},
	},

	mounted() {
		feather.replace();
		window.addEventListener('keydown', this.handleKeydown);
	},

	beforeUnmount() {
		window.removeEventListener('keydown', this.handleKeydown);
		document.body.style.overflow = '';
	},
};
</script>

<template>
	<section class="pt-10 sm:pt-14">

		<!-- Heading -->
		<div class="text-center">
			<p class="font-general-semibold text-2xl sm:text-5xl font-semibold mb-2 text-ternary-dark dark:text-ternary-light">
				{{ projectsHeading }}
			</p>
		</div>

		<!-- Statistics -->
		<div class="mt-8 grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3">

			<div class="rounded-xl border border-gray-200 dark:border-secondary-dark bg-secondary-light dark:bg-ternary-dark p-4 text-center">
				<p class="text-3xl font-bold text-primary-dark dark:text-ternary-light">
					{{ totalProjects }}
				</p>
				<p class="text-sm text-secondary-dark dark:text-ternary-light mt-1">
					Total Projects
				</p>
			</div>

			<div
				v-for="(total, category) in categoryCounts"
				:key="category"
				class="rounded-xl border border-gray-200 dark:border-secondary-dark bg-secondary-light dark:bg-ternary-dark p-4 text-center"
			>
				<p class="text-3xl font-bold text-primary-dark dark:text-ternary-light">
					{{ total }}
				</p>
				<p class="text-sm text-secondary-dark dark:text-ternary-light mt-1">
					{{ category }}
				</p>
			</div>

		</div>

		<!-- Search and Filter -->
		<div class="mt-10">
			<h3 class="text-center text-secondary-dark dark:text-ternary-light text-md sm:text-xl mb-4">
				Search projects by title or filter by category
			</h3>

			<div class="flex justify-between border-b border-primary-light dark:border-secondary-dark pb-3 gap-2">

				<div class="flex gap-2 flex-1">
					<span class="hidden sm:block bg-primary-light dark:bg-ternary-dark p-2.5 shadow-sm rounded-xl">
						<i data-feather="search" class="text-ternary-dark dark:text-ternary-light"></i>
					</span>

					<input
						v-model="searchProject"
						class="w-full sm:w-auto font-general-medium pl-3 pr-1 sm:px-4 py-2 border border-gray-200 dark:border-secondary-dark rounded-lg text-sm bg-secondary-light dark:bg-ternary-dark text-primary-dark dark:text-ternary-light"
						type="search"
						placeholder="Search Projects"
						aria-label="Search projects"
					/>
				</div>

				<ProjectsFilter @filter="selectedCategory = $event" />

			</div>
		</div>

		<!-- Result Count -->
		<div class="mt-5">
			<p class="text-sm text-secondary-dark dark:text-ternary-light">
				Showing
				<strong>{{ filteredProjects.length }}</strong>
				of
				<strong>{{ totalProjects }}</strong>
				projects
			</p>
		</div>

		<!-- Projects Grid -->
		<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 mt-6 gap-6 sm:gap-10">

			<ProjectSingle
				v-for="project in filteredProjects"
				:key="project.id"
				:project="project"
				@view-full="openProject"
			/>

		</div>

		<!-- Empty State -->
		<div v-if="filteredProjects.length === 0" class="text-center py-12 text-secondary-dark dark:text-ternary-light">
			<p class="text-lg font-semibold">No projects found</p>
			<p class="text-sm mt-2">Try another search keyword or category.</p>
		</div>

		<!-- PROJECT DETAIL MODAL -->
		<Teleport to="body">
			<Transition name="modal">
				<div
					v-if="selectedProject"
					class="fixed inset-0 z-[9999] bg-black/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6"
					@click.self="closeProject"
				>
					<div class="relative w-full max-w-5xl max-h-[95vh] overflow-y-auto bg-white dark:bg-ternary-dark rounded-2xl shadow-2xl">

						<!-- Modal Header -->
						<div class="sticky top-0 z-30 flex items-center justify-between px-5 py-4 border-b border-gray-200 dark:border-secondary-dark bg-white dark:bg-ternary-dark">

							<div>
								<p class="font-semibold text-lg text-gray-900 dark:text-white">
									{{ selectedProject.title }}
								</p>
								<p class="text-xs text-gray-500 mt-1">
									{{ selectedProject.category }}
								</p>
							</div>

							<button
								@click="closeProject"
								class="p-2 rounded-full hover:bg-gray-100 dark:hover:bg-gray-700 text-gray-600 dark:text-white"
								aria-label="Close modal"
							>
								<i data-feather="x"></i>
							</button>

						</div>

						<!-- Image Preview -->
						<div class="relative bg-gray-950 overflow-hidden h-[300px] sm:h-[500px] select-none">

							<ZoomImage
								v-if="false"
							/>

							<div class="absolute inset-0 flex items-center justify-center overflow-hidden"
								@wheel.prevent="zoomWheel"
							>
								<ZoomableProjectImage
									:key="selectedProject.id"
									:src="selectedProject.img"
								/>
							</div>

							<div class="absolute bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2 bg-black/70 backdrop-blur-md p-2 rounded-xl">

								<button
									@click="$refs.projectZoom.zoomOut()"
									class="p-2 text-white hover:bg-white/20 rounded-lg"
									title="Zoom Out"
								>
									<i data-feather="minus"></i>
								</button>

								<span class="text-white text-xs px-2">
									Zoom
								</span>

								<button
									@click="$refs.projectZoom.zoomIn()"
									class="p-2 text-white hover:bg-white/20 rounded-lg"
									title="Zoom In"
								>
									<i data-feather="plus"></i>
								</button>

								<button
									@click="$refs.projectZoom.resetZoom()"
									class="p-2 text-white hover:bg-white/20 rounded-lg"
									title="Reset Zoom"
								>
									<i data-feather="maximize"></i>
								</button>

							</div>

						</div>

						<!-- Project Information -->
						<div class="p-5 sm:p-7">

							<div class="flex flex-wrap gap-2 mb-5">

								<span class="px-3 py-1 text-xs font-semibold rounded-full bg-green-100 text-green-800">
									{{ selectedProject.category }}
								</span>

								<span class="px-3 py-1 text-xs font-semibold rounded-full bg-blue-100 text-blue-800">
									{{ selectedProject.stack }}
								</span>

							</div>

							<h3 class="text-xl font-bold text-gray-900 dark:text-white mb-3">
								About This Project
							</h3>

							<p class="text-sm leading-7 text-gray-600 dark:text-gray-300">
								{{ selectedProject.description }}
							</p>

							<div class="mt-6">
								<h4 class="font-semibold text-gray-900 dark:text-white mb-3">
									Technology Stack
								</h4>

								<div class="flex flex-wrap gap-2">
									<span
										v-for="tech in selectedProject.languages.split(' ')"
										:key="tech"
										class="px-3 py-2 text-xs rounded-lg bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-200"
									>
										{{ tech }}
									</span>
								</div>
							</div>

							<div class="mt-7 flex justify-end">
								<a
									v-if="selectedProject.link && selectedProject.link !== '/'"
									:href="selectedProject.link"
									target="_blank"
									rel="noopener noreferrer"
									class="px-5 py-3 rounded-lg bg-green-700 hover:bg-green-800 text-white text-sm font-semibold"
								>
									Visit Project
									<i data-feather="external-link" class="inline ml-2 w-4"></i>
								</a>
							</div>

						</div>

					</div>
				</div>
			</Transition>
		</Teleport>

	</section>
</template>

<script>
// This section is intentionally empty.
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
	transition: all 0.25s ease;
}

.modal-enter-from,
.modal-leave-to {
	opacity: 0;
}

.modal-enter-active > div,
.modal-leave-active > div {
	transition: transform 0.25s ease;
}

.modal-enter-from > div,
.modal-leave-to > div {
	transform: scale(0.95);
}
</style>
