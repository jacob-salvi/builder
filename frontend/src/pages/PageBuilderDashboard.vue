<template>
	<component :is="builderStore.isSmallScreen ? DashboardMobile : DashboardDesktop">
		<div v-if="activeItem" class="flex h-full w-full flex-1 flex-col overflow-hidden">
			<component
				:is="activeItem.component"
				v-bind="activeItem.props?.()"
				:path="itemPath"
				:navigate="navigateItem" />
		</div>
		<!-- a dev plugin registers after the first render, so a missing item waits here instead of redirecting -->
		<div
			v-else-if="route.params.item"
			class="flex w-full flex-1 flex-col items-center justify-center gap-3 text-p-sm text-ink-gray-5">
			{{ __("This view is not available. Its plugin may be off or still loading.") }}
			<Button :label="__('Go to All Pages')" @click="router.push({ name: 'home' })" />
		</div>
		<DashboardItemList v-else-if="route.name === 'dashboard-items'" />
		<DashboardSettings v-else-if="route.meta.settings" :pane-name="route.params.pane as string" />
		<div v-else class="flex w-full flex-1 flex-col overflow-hidden">
			<DashboardToolbar v-if="!builderStore.isSmallScreen" class="sticky top-0" />
			<DashboardHead />
			<DashboardContent />
		</div>
	</component>
	<BuilderCommandPalette />
	<TemplatesDialog />
	<Dialog v-model="showSettingsDialog" :dismissable="false" size="5xl" bare>
		<DialogTitle class="sr-only">{{ __("Global Builder Settings") }}</DialogTitle>
		<DialogDescription class="sr-only">
			{{ __("Configure global settings for this builder project.") }}
		</DialogDescription>
		<BuilderSettings @close="showSettingsDialog = false" :onlyGlobal="true" bare />
	</Dialog>
</template>
<script setup lang="ts">
import BuilderCommandPalette from "@/components/BuilderCommandPalette.vue";
import DashboardContent from "@/components/DashboardContent.vue";
import DashboardDesktop from "@/components/DashboardDesktop.vue";
import DashboardHead from "@/components/DashboardHead.vue";
import { dashboardItems } from "@/components/DashboardItems";
import DashboardItemList from "@/components/DashboardMobile/DashboardItemList.vue";
import DashboardMobile from "@/components/DashboardMobile/DashboardMobile.vue";
import DashboardSettings from "@/components/DashboardMobile/DashboardSettings.vue";
import DashboardToolbar from "@/components/DashboardToolbar.vue";
import TemplatesDialog from "@/components/Templates/TemplatesDialog.vue";
import { useDashboardState } from "@/composables/useDashboardState";
import router from "@/router";
import useBuilderStore from "@/stores/builderStore";
import { __ } from "@/translation";
import { prefetchBuilderSettings, prefetchTemplateGallery } from "@/utils/prefetch";
import { shareScreen } from "@/utils/sharedScreen";
import { Dialog } from "frappe-ui";
import { DialogDescription, DialogTitle } from "reka-ui";
import { computed, defineAsyncComponent, onMounted } from "vue";
import { useRoute } from "vue-router";

const BuilderSettings = defineAsyncComponent(() => import("@/components/BuilderSettings.vue"));
const builderStore = useBuilderStore();
const { showSettingsDialog } = useDashboardState();
const route = useRoute();
shareScreen(() => "dashboard");
const activeItem = computed(() =>
	dashboardItems.visible.value.find((item) => item.name === route.params.item),
);

const itemPath = computed(() => [route.params.path ?? []].flat());
const navigateItem = (path: string[], { replace = false } = {}) => {
	const location = { name: "dashboard-item", params: { item: route.params.item, path } };
	return replace ? router.replace(location) : router.push(location);
};

onMounted(() => {
	prefetchBuilderSettings();
	prefetchTemplateGallery();
});
</script>
