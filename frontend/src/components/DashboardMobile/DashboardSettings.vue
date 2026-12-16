<template>
	<template v-if="builderStore.isSmallScreen">
		<PageHeaderMobile v-if="paneName" :title="pane?.title">
			<template #prefix>
				<PageHeaderBackButton :fallback-route="{ name: 'settings' }" />
			</template>
		</PageHeaderMobile>
		<DashboardMobileHeader v-else :title="__('Settings')" />
	</template>
	<div v-if="!settingsLoaded" class="p-4 text-p-base text-ink-gray-5">{{ __("Loading...") }}</div>
	<div v-else-if="pane" :class="{ 'px-4 pb-10 pt-4': !pane.bare }">
		<component :is="pane.component" />
	</div>
	<div v-else role="list" class="flex flex-col p-2">
		<ItemListRow
			v-for="item in globalItems"
			:key="item.name"
			size="lg"
			class="cursor-pointer"
			role="listitem"
			tabindex="0"
			@click="openPane(item.name)"
			@keydown.enter="openPane(item.name)">
			<template #prefix>
				<Icon :icon="item.icon" class="size-4 text-ink-gray-6" />
			</template>
			{{ item.label }}
			<template #suffix>
				<span class="lucide-chevron-right size-4 text-ink-gray-5" aria-hidden="true" />
			</template>
		</ItemListRow>
	</div>
</template>
<script setup lang="ts">
import DashboardMobileHeader from "@/components/DashboardMobile/DashboardMobileHeader.vue";
import { settingsItems } from "@/components/Settings";
import { loadSettings } from "@/data/builderSettings";
import { __ } from "@/translation";
import useBuilderStore from "@/stores/builderStore";
import { Icon, ItemListRow, PageHeaderBackButton, PageHeaderMobile } from "frappe-ui";
import { computed, onMounted, ref } from "vue";
import { useRouter } from "vue-router";

const props = defineProps<{ paneName?: string }>();

const router = useRouter();
const builderStore = useBuilderStore();
const settingsLoaded = ref(false);
// the dashboard has no current page, so only the global panes apply, as in the settings dialog's onlyGlobal mode
const globalItems = computed(() =>
	settingsItems.visible.value.filter((item) => item.group === "Global" && !item.disabled),
);
const pane = computed(() => globalItems.value.find((item) => item.name === props.paneName));
const openPane = (name: string) => router.push({ name: "settings-pane", params: { pane: name } });

onMounted(async () => {
	await loadSettings();
	settingsLoaded.value = true;
});
</script>
