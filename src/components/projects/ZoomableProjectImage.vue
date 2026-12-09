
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
			};
		},
	},

	methods: {
		zoomIn() {
			this.scale = Math.min(5, this.scale + 0.25);
		},

		zoomOut() {
			this.scale = Math.max(1, this.scale - 0.25);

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
			if (this.scale <= 1) return;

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
	<div
		class="w-full h-full flex items-center justify-center overflow-hidden touch-none"
		@wheel.prevent="wheelZoom"
		@pointerdown="startDrag"
		@pointermove="moveDrag"
		@pointerup="stopDrag"
		@pointercancel="stopDrag"
		@dblclick.prevent="handleDoubleClick"
	>
		<img
			:src="imageSrc"
			alt="Project preview"
			draggable="false"
			:style="imageStyle"
			class="max-w-full max-h-full object-contain transition-transform duration-100"
		/>
	</div>
</template>
