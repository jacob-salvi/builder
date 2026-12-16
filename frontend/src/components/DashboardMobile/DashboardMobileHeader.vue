<template>
	<PageHeaderMobile :title="title">
		<template #prefix>
			<!-- a nested view puts its back button here -->
			<slot name="prefix">
				<AdaptiveDropdown :options="appMenuItems" :title="__('Builder')">
					<Button variant="ghost" :label="__('Menu')">
						<template #icon><img :src="builderLogo" alt="" class="size-5" /></template>
					</Button>
				</AdaptiveDropdown>
			</slot>
		</template>
		<template #suffix v-if="$slots.suffix">
			<slot name="suffix" />
		</template>
	</PageHeaderMobile>
</template>
<script setup lang="ts">
import AdaptiveDropdown from "@/components/Controls/AdaptiveDropdown.vue";
import { useDashboardAppMenu } from "@/composables/useDashboardAppMenu";
import { __ } from "@/translation";
import { Button, PageHeaderMobile } from "frappe-ui";
import builderLogo from "/builder_logo.png";

defineProps<{ title?: string }>();
const appMenuItems = useDashboardAppMenu();
</script>
