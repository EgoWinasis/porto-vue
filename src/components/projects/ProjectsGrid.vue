
<script>
import feather from 'feather-icons';
import ProjectsFilter from './ProjectsFilter.vue';
import ProjectSingle from './ProjectSingle.vue';
import ZoomableProjectImage from './ZoomableProjectImage.vue';
import projects from '../../data/projects';

export default {
	components: {
		ProjectSingle,
		ProjectsFilter,
		ZoomableProjectImage,
	},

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

		// Sumber kategori yang sama untuk summary dan filter
		categories() {
			return [...new Set(
				this.projects
					.map(item => item.category)
					.filter(Boolean)
			)];
		},

		categoryCounts() {
			return this.categories.map(category => ({
				name: category,
				total: this.projects.filter(
					item => item.category === category
				).length,
			}));
		},

		filteredProjects() {
			let result = this.projects;

			if (this.selectedCategory) {
				result = result.filter(item =>
					item.category.toLowerCase() ===
					this.selectedCategory.toLowerCase()
				);
			}

			if (this.searchProject.trim()) {
				const search = this.searchProject.toLowerCase();

				result = result.filter(item =>
					(item.title || '').toLowerCase().includes(search)
				);
			}

			return result;
		},
	},

	methods: {
		openProject(project) {
			this.selectedProject = project;
			document.body.style.overflow = 'hidden';

			this.$nextTick(() => {
				feather.replace();
			});
		},

		closeProject() {
			this.selectedProject = null;
			document.body.style.overflow = '';
		},

		selectCategory(category) {
			this.selectedCategory =
				this.selectedCategory === category ? '' : category;
		},

		handleKeydown(event) {
			if (event.key === 'Escape' && this.selectedProject) {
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

			<!-- Total Projects -->
			<button
				@click="selectedCategory = ''"
				class="rounded-xl border p-4 text-center transition duration-200"
				:class="!selectedCategory
					? 'border-green-600 bg-green-50 dark:bg-green-900/20'
					: 'border-gray-200 dark:border-secondary-dark bg-secondary-light dark:bg-ternary-dark hover:border-green-500'"
			>
				<p class="text-3xl font-bold text-primary-dark dark:text-ternary-light">
					{{ totalProjects }}
				</p>
				<p class="text-sm text-secondary-dark dark:text-ternary-light mt-1">
					Total Projects
				</p>
			</button>

			<!-- Category Summary -->
			<button
				v-for="category in categoryCounts"
				:key="category.name"
				@click="selectCategory(category.name)"
				class="rounded-xl border p-4 text-center transition duration-200"
				:class="selectedCategory === category.name
					? 'border-green-600 bg-green-50 dark:bg-green-900/20'
					: 'border-gray-200 dark:border-secondary-dark bg-secondary-light dark:bg-ternary-dark hover:border-green-500'"
			>
				<p class="text-3xl font-bold text-primary-dark dark:text-ternary-light">
					{{ category.total }}
				</p>
				<p class="text-sm text-secondary-dark dark:text-ternary-light mt-1">
					{{ category.name }}
				</p>
			</button>

		</div>

		<!-- Search and Filter -->
		<div class="mt-10">
			<h3 class="text-center text-secondary-dark dark:text-ternary-light text-md sm:text-xl mb-4">
				Search projects by title or filter by category
			</h3>

			<div class="flex flex-col sm:flex-row justify-between border-b border-primary-light dark:border-secondary-dark pb-3 gap-3">

				<div class="flex gap-2 flex-1">
					<span class="hidden sm:block bg-primary-light dark:bg-ternary-dark p-2.5 shadow-sm rounded-xl">
						<i data-feather="search" class="text-ternary-dark dark:text-ternary-light"></i>
					</span>

					<input
						v-model="searchProject"
						class="w-full font-general-medium pl-3 pr-1 sm:px-4 py-2 border border-gray-200 dark:border-secondary-dark rounded-lg text-sm bg-secondary-light dark:bg-ternary-dark text-primary-dark dark:text-ternary-light"
						type="search"
						placeholder="Search Projects"
						aria-label="Search projects"
					/>
				</div>

				<ProjectsFilter @filter="selectedCategory = $event" />

			</div>
		</div>

		<!-- Result Count -->
		<div class="mt-5 flex flex-wrap items-center justify-between gap-2">
			<p class="text-sm text-secondary-dark dark:text-ternary-light">
				Showing
				<strong>{{ filteredProjects.length }}</strong>
				of
				<strong>{{ totalProjects }}</strong>
				projects
			</p>

			<button
				v-if="selectedCategory || searchProject"
				@click="selectedCategory = ''; searchProject = ''"
				class="text-sm font-semibold text-green-700 hover:text-green-800 dark:text-green-400"
			>
				Clear filters
			</button>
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
		<div
			v-if="filteredProjects.length === 0"
			class="text-center py-12 text-secondary-dark dark:text-ternary-light"
		>
			<p class="text-lg font-semibold">No projects found</p>
			<p class="text-sm mt-2">
				Try another search keyword or category.
			</p>
		</div>

		<!-- PROJECT MODAL -->
		<Teleport to="body">
			<Transition name="modal">
				<div
					v-if="selectedProject"
					class="fixed inset-0 z-[9999] bg-black/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6"
					@click.self="closeProject"
				>
					<div class="relative w-full max-w-5xl max-h-[95vh] overflow-y-auto bg-white dark:bg-ternary-dark rounded-2xl shadow-2xl">

						<!-- Header -->
						<div class="sticky top-0 z-30 flex items-center justify-between px-5 py-4 border-b border-gray-200 dark:border-secondary-dark bg-white dark:bg-ternary-dark">

							<div class="min-w-0 pr-4">
								<p class="font-semibold text-lg text-gray-900 dark:text-white truncate">
									{{ selectedProject.title }}
								</p>
								<p class="text-xs text-gray-500 mt-1">
									{{ selectedProject.category }}
								</p>
							</div>

							<button
								@click="closeProject"
								class="shrink-0 p-2 rounded-full hover:bg-gray-100 dark:hover:bg-gray-700 text-gray-600 dark:text-white"
								aria-label="Close modal"
							>
								<i data-feather="x"></i>
							</button>
						</div>

						<!-- Image Preview -->
						<div class="relative bg-gray-950 overflow-hidden h-[300px] sm:h-[500px] select-none">
							<ZoomableProjectImage
								:key="selectedProject.id"
								:src="selectedProject.img"
							/>
						</div>

						<!-- Project Information -->
						<div class="p-5 sm:p-7">

							<div class="flex flex-wrap gap-2 mb-5">
								<span class="px-3 py-1 text-xs font-semibold rounded-full bg-green-100 text-green-800">
									{{ selectedProject.category }}
								</span>

								<span
									v-if="selectedProject.stack"
									class="px-3 py-1 text-xs font-semibold rounded-full bg-blue-100 text-blue-800"
								>
									{{ selectedProject.stack }}
								</span>
							</div>

							<h3 class="text-xl font-bold text-gray-900 dark:text-white mb-3">
								About This Project
							</h3>

							<p class="text-sm leading-7 text-gray-600 dark:text-gray-300">
								{{ selectedProject.description }}
							</p>

							<div
								v-if="selectedProject.languages"
								class="mt-6"
							>
								<h4 class="font-semibold text-gray-900 dark:text-white mb-3">
									Technology Stack
								</h4>

								<div class="flex flex-wrap gap-2">
									<span
										v-for="tech in selectedProject.languages.split(' ').filter(Boolean)"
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
									class="px-5 py-3 rounded-lg bg-green-700 hover:bg-green-800 text-white text-sm font-semibold transition"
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

<style scoped>
.modal-enter-active,
.modal-leave-active {
	transition: opacity 0.25s ease;
}

.modal-enter-from,
.modal-leave-to {
	opacity: 0;
}
</style>
