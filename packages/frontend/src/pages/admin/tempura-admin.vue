<!--
SPDX-FileCopyrightText: lqvp
SPDX-License-Identifier: AGPL-3.0-only
-->

<template>
<PageWithHeader>
	<div class="_spacer" style="--MI_SPACER-w: 700px; --MI_SPACER-min: 16px; --MI_SPACER-max: 32px;">
		<SearchMarker
			path="/admin/tempura-admin"
			:label="i18n.ts.originalFeature"
			:keywords="['tempura', 'fork', 'original', 'admin']"
			icon="ti ti-git-fork"
			:inlining="[
				'tempuraAdminRegistration',
				'tempuraAdminFederation',
				'tempuraAdminModeration',
				'tempuraAdminIntegrations',
				'tempuraAdminAppearance',
				'tempuraAdminUserExperience',
			]"
		>
			<MkSuspense :p="init">
				<div v-if="instance" class="_gaps_m">
					<MkTempuraUpdateStatus/>
					<form v-if="hana" class="_gaps_s" @submit.prevent="saveHana">
						<label>{{ i18n.ts._hana.useHanaEntrance }} <input v-model="hana.useHanaEntrance" type="checkbox"/></label>

						<label>{{ i18n.ts._hana.hanaThemeColor }} <input v-model="hana.hanaThemeColor" type="text"/></label>

						<label>{{ i18n.ts._hana.hanaThemeAltColor }} <input v-model="hana.hanaThemeAltColor" type="text"/></label>

						<label>{{ i18n.ts._hana.hanaThemeWeakOpacity }} <input v-model="hana.hanaThemeWeakOpacity" type="number" required step="any"/></label>

						<label>{{ i18n.ts._hana.hanaModeIcon }} <input v-model="hana.hanaModeIcon" type="text"/></label>

						<label>{{ i18n.ts._hana.hanaModeIconSize }} <input v-model="hana.hanaModeIconSize" type="number" required step="any"/></label>

						<label>{{ i18n.ts._hana.hanaModeIconRadius }} <input v-model="hana.hanaModeIconRadius" type="number" required step="any"/></label>

						<label>{{ i18n.ts._hana.hanaModeBackground }} <input v-model="hana.hanaModeBackground" type="text"/></label>

						<button type="submit">{{ i18n.ts.save }}</button>
					</form>
					<RegistrationCategory :meta="instance"/>
					<FederationCategory :meta="instance"/>
					<ModerationCategory :meta="instance"/>
					<IntegrationsCategory :meta="instance"/>
					<AppearanceCategory :meta="instance"/>
					<UserExperienceCategory :meta="instance"/>
				</div>
			</MkSuspense>
		</SearchMarker>
	</div>
</PageWithHeader>
</template>

<script lang="ts" setup>
import * as os from '@/os.js';
import { ref } from 'vue';
import RegistrationCategory from './tempura/categories/RegistrationCategory.vue';
import FederationCategory from './tempura/categories/FederationCategory.vue';
import ModerationCategory from './tempura/categories/ModerationCategory.vue';
import IntegrationsCategory from './tempura/categories/IntegrationsCategory.vue';
import AppearanceCategory from './tempura/categories/AppearanceCategory.vue';
import UserExperienceCategory from './tempura/categories/UserExperienceCategory.vue';
import type * as Misskey from 'misskey-js';
import { definePage } from '@/page.js';
import { i18n } from '@/i18n.js';
import { misskeyApi } from '@/utility/misskey-api.js';
import MkTempuraUpdateStatus from '@/components/MkTempuraUpdateStatus.vue';

const instance = ref<Misskey.Endpoints['admin/meta']['res'] | null>(null);

async function init() {
	instance.value = await misskeyApi('admin/meta');
    hana.value = defaults(instance.value);
}

function defaults(meta: NonNullable<typeof instance.value>) { return {
	useHanaEntrance: meta.useHanaEntrance,
	hanaThemeColor: meta.hanaThemeColor || '#fd709a',
	hanaThemeAltColor: meta.hanaThemeAltColor || '#f77062',
	hanaThemeWeakOpacity: meta.hanaThemeWeakOpacity ?? 0.2,
	hanaModeIcon: meta.hanaModeIcon,
	hanaModeIconSize: meta.hanaModeIconSize ?? 128,
	hanaModeIconRadius: meta.hanaModeIconRadius ?? 50,
	hanaModeBackground: meta.hanaModeBackground,
}; }
const hana = ref<ReturnType<typeof defaults> | null>(null);
async function saveHana() {
    const state = hana.value;
    if (!state) return;
	const hexColorRegex = /^#([A-Fa-f0-9]{6})$/;
	if (!hexColorRegex.test(state.hanaThemeColor) || !hexColorRegex.test(state.hanaThemeAltColor)) {
		os.alert({
			type: 'error',
			text: 'カラーコードの形式が正しくありません (#000000 形式で入力してください)',
		});
		return;
	}

	if (state.hanaThemeWeakOpacity < 0 || state.hanaThemeWeakOpacity > 1) {
		os.alert({
			type: 'error',
			text: '透明度は0から1の間で指定してください',
		});
		return;
	}

	if (state.hanaModeIconSize < 0) {
		os.alert({
			type: 'error',
			text: 'アイコンサイズは0以上の値を指定してください',
		});
		return;
	}

	if (state.hanaModeIconRadius < 0 || state.hanaModeIconRadius > 100) {
		os.alert({
			type: 'error',
			text: '角丸の値は0から100の間で指定してください',
		});
		return;
	}

	await os.apiWithDialog('admin/update-meta', {
		useHanaEntrance: state.useHanaEntrance,
		hanaThemeColor: state.hanaThemeColor,
		hanaThemeAltColor: state.hanaThemeAltColor,
		hanaThemeWeakOpacity: state.hanaThemeWeakOpacity,
		hanaModeIcon: state.hanaModeIcon,
		hanaModeIconSize: state.hanaModeIconSize,
		hanaModeIconRadius: state.hanaModeIconRadius,
		hanaModeBackground: state.hanaModeBackground,
	});
	await init();
}

definePage(() => ({
	title: i18n.ts.originalFeature,
	icon: 'ti ti-git-fork',
}));
</script>
