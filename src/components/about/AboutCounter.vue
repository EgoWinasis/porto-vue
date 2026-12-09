
<script>
import counter from 'vue3-autocounter';
import projects from '../../data/projects';

export default {
	components: {
		counter,
	},

	data() {
		return {
			experienceTitle: 'Years of Experience',
			githubTitle: 'Stars on GitHub',
			feedbackTitle: 'Positive Feedback',
			projectsTitle: 'Projects Completed',
			startYear: 2020,
			feedback: 92,
		};
	},

	computed: {
		// Pengalaman dihitung sejak tahun 2020
		experienceYears() {
			return Math.max(
				0,
				new Date().getFullYear() - this.startYear
			);
		},

		// Jumlah Stars mengikuti jumlah project
		totalGithubStars() {
			return projects.length;
		},

		// Jumlah project otomatis dari projects.js
		totalProjects() {
			return projects.length;
		},
	},
};
</script>

<template>
	<div class="mt-10 sm:mt-20 bg-primary-light dark:bg-ternary-dark shadow-sm">

		<div
			class="font-general-regular container mx-auto py-16 sm:py-20 px-5 grid grid-cols-2 lg:grid-cols-4 gap-10 text-center"
		>

			<!-- Years of Experience -->
			<div>
				<counter
					:startAmount="0"
					:endAmount="experienceYears"
					:duration="2"
					:autoinit="true"
					class="font-general-medium text-4xl font-bold text-secondary-dark dark:text-secondary-light mb-2"
				/>

				<span class="block text-sm sm:text-md text-ternary-dark dark:text-ternary-light">
					{{ experienceTitle }}
				</span>
			</div>

			<!-- GitHub Stars -->
			<div>
				<counter
					:startAmount="0"
					:endAmount="totalGithubStars"
					:duration="2"
					:autoinit="true"
					class="font-general-medium text-4xl font-bold text-secondary-dark dark:text-secondary-light mb-2"
				/>

				<span class="block text-sm sm:text-md text-ternary-dark dark:text-ternary-light">
					{{ githubTitle }}
				</span>
			</div>

			<!-- Positive Feedback -->
			<div>
				<counter
					:startAmount="0"
					:endAmount="feedback"
					:duration="2"
					suffix="%"
					:autoinit="true"
					class="font-general-medium text-4xl font-bold text-secondary-dark dark:text-secondary-light mb-2"
				/>

				<span class="block text-sm sm:text-md text-ternary-dark dark:text-ternary-light">
					{{ feedbackTitle }}
				</span>
			</div>

			<!-- Projects Completed -->
			<div>
				<counter
					:startAmount="0"
					:endAmount="totalProjects"
					:duration="2"
					:autoinit="true"
					class="font-general-medium text-4xl font-bold text-secondary-dark dark:text-secondary-light mb-2"
				/>

				<span class="block text-sm sm:text-md text-ternary-dark dark:text-ternary-light">
					{{ projectsTitle }}
				</span>
			</div>

		</div>
	</div>
</template>
