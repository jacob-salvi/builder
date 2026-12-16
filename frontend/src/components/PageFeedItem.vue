<template>
	<router-link :to="{ name: 'builder', params: { pageId: page.page_name } }" class="block">
		<div class="aspect-video w-full bg-surface-gray-1">
			<img
				v-if="previewURL && !previewFailed"
				:src="previewURL"
				alt=""
				class="size-full object-cover object-top"
				@error="previewFailed = true" />
		</div>
		<div class="flex items-center gap-3 px-3 py-3">
			<p class="min-w-0 flex-1 truncate text-base font-medium text-ink-gray-9">
				{{ page.page_title || page.page_name }}
			</p>
			<span class="flex shrink-0 items-center gap-1.5 text-base text-ink-gray-5">
				<span class="size-1.5 rounded-full" :class="status.dotClass" />
				{{ status.label }}
			</span>
		</div>
	</router-link>
</template>
<script setup lang="ts">
import { BuilderPage } from "@/types/doctypes";
import { getPageStatus } from "@/utils/pageStatus";
import { computed, ref } from "vue";

const props = defineProps<{
	page: BuilderPage;
}>();

const status = computed(() => getPageStatus(props.page));
const previewFailed = ref(false);
const previewURL = computed(() => {
	const url = props.page.meta_image || props.page.preview;
	return url?.endsWith("/fallback.png") ? "" : url;
});
</script>
