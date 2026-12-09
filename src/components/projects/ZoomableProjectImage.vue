
<script>
export default {
	props: {
		src: {
			type: [String, Object],
			required: true,
		},
	},

	data() {
		return {
			scale: 1,
			x: 0,
			y: 0,
			dragging: false,
			startX: 0,
			startY: 0,
		};
	},

	computed: {
		imageSrc() {
			return typeof this.src === 'string'
				? this.src
				: this.src?.default;
		},

		imageStyle() {
			return {
				transform: `translate(${this.x}px, ${this.y}px) scale(${this.scale})`,
				cursor: this.scale > 1
					? (this.dragging ? 'grabbing' : 'grab')
					: 'zoom-in',
				transition: this.dragging
					? 'none'
					: 'transform 0.2s ease-out',
			};
		},

		zoomPercentage() {
			return Math.round(this.scale * 100);
		},
	},

	methods: {
		zoomIn() {
			this.scale = Math.min(5, +(this.scale + 0.25).toFixed(2));
		},

		zoomOut() {
			this.scale = Math.max(1, +(this.scale - 0.25).toFixed(2));

			if (this.scale === 1) {
				this.x = 0;
				this.y = 0;
			}
		},

		resetZoom() {
			this.scale = 1;
			this.x = 0;
			this.y = 0;
		},

		startDrag(event) {
			if (this.scale <= 1 || event.button !== 0) return;

			this.dragging = true;
			this.startX = event.clientX - this.x;
			this.startY = event.clientY - this.y;

			event.currentTarget.setPointerCapture(event.pointerId);
		},

		moveDrag(event) {
			if (!this.dragging) return;

			this.x = event.clientX - this.startX;
			this.y = event.clientY - this.startY;
		},

		stopDrag() {
			this.dragging = false;
		},

		wheelZoom(event) {
			if (event.deltaY < 0) {
				this.zoomIn();
			} else {
				this.zoomOut();
			}
		},

		handleDoubleClick() {
			if (this.scale > 1) {
				this.resetZoom();
			} else {
				this.zoomIn();
			}
		},
	},
};
</script>

<template>
	<div class="relative w-full h-full bg-[#111827] overflow-hidden select-none">

		<!-- Background Decoration -->
		<div class="absolute inset-0 opacity-[0.08]"
			style="background-image: radial-gradient(#ffffff 1px, transparent 1px); background-size: 24px 24px;">
		</div>

		<!-- Image Container -->
		<div
			class="absolute inset-0 flex items-center justify-center overflow-hidden"
			@wheel.prevent="wheelZoom"
			@pointerdown="startDrag"
			@pointermove="moveDrag"
			@pointerup="stopDrag"
			@pointercancel="stopDrag"
			@dblclick.prevent="handleDoubleClick"
		>
			<img
				v-if="imageSrc"
				:src="imageSrc"
				alt="Project preview"
				draggable="false"
				:style="imageStyle"
				class="relative z-10 max-w-[95%] max-h-[90%] object-contain rounded-lg shadow-2xl"
			/>

			<div v-else class="text-gray-400 text-sm">
				Image not available
			</div>
		</div>

		<!-- Top Information -->
		<div class="absolute top-4 left-4 z-20 flex items-center gap-2">
			<div class="flex items-center gap-2 px-3 py-2 rounded-lg bg-black/50 backdrop-blur-md border border-white/10">
				<span class="w-2 h-2 rounded-full bg-green-400"></span>
				<span class="text-white text-xs font-medium">
					Image Preview
				</span>
			</div>
		</div>

		<!-- Zoom Indicator -->
		<div class="absolute top-4 right-4 z-20">
			<div class="px-3 py-2 rounded-lg bg-black/50 backdrop-blur-md border border-white/10">
				<span class="text-white text-xs font-semibold tabular-nums">
					{{ zoomPercentage }}%
				</span>
			</div>
		</div>

		<!-- Zoom Controls -->
		<div class="absolute bottom-5 left-1/2 -translate-x-1/2 z-30">
			<div class="flex items-center gap-1.5 p-1.5 rounded-2xl bg-[#202938]/95 backdrop-blur-xl border border-white/10 shadow-2xl">

				<!-- Zoom Out -->
				<button
					@click.stop="zoomOut"
					:disabled="scale <= 1"
					class="w-10 h-10 flex items-center justify-center rounded-xl text-white hover:bg-white/10 disabled:opacity-30 disabled:cursor-not-allowed transition"
					title="Zoom Out"
				>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="w-5 h-5">
						<path d="M5 12h14"/>
					</svg>
				</button>

				<!-- Percentage -->
				<div class="min-w-[65px] text-center">
					<span class="text-white text-sm font-semibold tabular-nums">
						{{ zoomPercentage }}%
					</span>
				</div>

				<!-- Zoom In -->
				<button
					@click.stop="zoomIn"
					:disabled="scale >= 5"
					class="w-10 h-10 flex items-center justify-center rounded-xl text-white hover:bg-white/10 disabled:opacity-30 disabled:cursor-not-allowed transition"
					title="Zoom In"
				>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="w-5 h-5">
						<path d="M12 5v14M5 12h14"/>
					</svg>
				</button>

				<div class="w-px h-6 bg-white/15 mx-1"></div>

				<!-- Reset -->
				<button
					@click.stop="resetZoom"
					class="w-10 h-10 flex items-center justify-center rounded-xl text-white hover:bg-white/10 transition"
					title="Reset Zoom"
				>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="w-5 h-5">
						<path d="M3 12a9 9 0 1 0 3-6.7L3 8"/>
						<path d="M3 3v5h5"/>
					</svg>
				</button>

			</div>
		</div>

		<!-- Bottom Hint -->
		<div class="absolute bottom-2 right-3 z-20 hidden sm:block">
			<p class="text-[10px] text-gray-400">
				Scroll to zoom · Drag to move · Double click to reset
			</p>
		</div>

	</div>
</template>
