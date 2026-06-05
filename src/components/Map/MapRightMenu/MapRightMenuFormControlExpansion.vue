<template>
	<MapRightMenuExpansion class="MapRightMenuControlExpansion">
		<template #header>
			<div class="MapRightMenuControlExpansion__header">
				<div>Параметры отображения</div>
			</div>
		</template>

		<div class="MapRightMenuControlExpansion__content">
			<v-checkbox
				v-model="showForm_"
				hide-details
				dense
				class="MapToggleMode__week-checkbox"
			>
				<template #label>
					<div class="MapToggleMode__week-checkbox-label">
						Итоговый контроль
					</div>
				</template>
			</v-checkbox>
			<v-checkbox
				v-model="showLoad_"
				hide-details
				dense
				class="MapToggleMode__week-checkbox"
			>
				<template #label>
					<div class="MapToggleMode__week-checkbox-label">Нагрузка</div>
				</template>
			</v-checkbox>
			<v-btn
				color="blue darken-1"
				class="MapToggleMode__view-btn mt-3"
				block
				dark
				@click="changeTableMode"
			>
				<v-icon :size="18" class="mr-2">mdi-table-edit</v-icon>
				Изменить вид таблицы
			</v-btn>
			<v-btn
				color="success darken-1"
				class="MapToggleMode__legend-btn"
				@click="legendVisible = !legendVisible"
			>
				<v-icon :size="18" class="mr-2">
					{{ legendVisible ? 'mdi-eye-off' : 'mdi-eye' }}</v-icon
				>
				Легенда
			</v-btn>

			<v-expand-transition>
				<div v-if="legendVisible" class="MapToggleMode__legend">
					<p><strong>Лек</strong> - лекции</p>
					<p><strong>Сем</strong> - семинарские занятия</p>
					<p><strong>Пр</strong> - практические занятия</p>
					<p><strong>Лаб</strong> - лабораторные работы</p>
					<p><strong>КП</strong> - курсовой проект</p>
					<p><strong>КР</strong> - курсовая работа</p>
					<p><strong>УП</strong> - учебная практика</p>
					<p><strong>ПП</strong> - производственная практика</p>
					<p><strong>ГЭК</strong> - государственный экзамен</p>
					<p><strong>ПДП</strong> - преддипломная практика</p>
					<p><strong>ГАК</strong> - государственная аттестационная комиссия</p>
					<p><strong>НИП</strong> - научно-исследовательская практика</p>
					<p><strong>СиПЗ</strong> - семинарские и практические занятия</p>
					<p><strong>ПрП</strong> - прочая практика</p>
					<p><strong>НИР</strong> - научно-исследовательская работа</p>
					<p><strong>П</strong> - практика</p>
					<p><strong>К</strong> - консультации</p>
				</div>
			</v-expand-transition>
		</div>
	</MapRightMenuExpansion>
</template>

<script>
import MapRightMenuExpansion from '@components/Map/MapRightMenu/common/MapRightMenuExpansion.vue'
import { mapMutations } from 'vuex'
import MapsService from '@services/Maps/MapsService'

export default {
	name: 'MapRightMenuControlExpansion',
	components: { MapRightMenuExpansion },

	props: {
		value: {
			type: Boolean,
			required: false,
			default: false,
		},
		currentControlTypeId: {
			type: Number,
			default: null,
		},
		showForm: {
			type: Boolean,
			default: false,
		},
		showLoad: {
			type: Boolean,
			default: false,
		},
		showChangeModeBtn: {
			type: Boolean,
			default: true,
		},
	},

	data: () => ({
		legendVisible: false,
		MapsService,
	}),

	computed: {
		value_: {
			get() {
				return this.value
			},
			set(value) {
				this.$emit('input', value)
			},
		},
		showForm_: {
			get() {
				return this.showForm
			},
			set() {
				this.changeShowForm()
			},
		},
		showLoad_: {
			get() {
				return this.showLoad
			},
			set() {
				this.changeShowLoad()
			},
		},
	},

	methods: {
		...mapMutations('Map', ['changeShowForm', 'changeShowLoad']),
		changeTableMode() {
			this.$emit('clickChangeMode')
		},
	},
}
</script>

<style lang="sass">
.MapRightMenuControlExpansion
    &__radio-group
        .v-input--radio-group__input
            gap: 8px

    &__label
        margin-left: 8px

    .v-input--selection-controls
        margin-top: 0 !important
.MapToggleMode__view-btn
    font-size: 14px
    margin-bottom: 10px !important
.MapToggleMode__legend-btn
    margin-top: 10px
.MapToggleMode__legend
    margin-top: 10px
    font-size: 14px
    color: white
.MapToggleMode__week-checkbox-label
    font-size: 14px
.MapToggleMode__legend p
    margin: 0
    width: 190px
</style>
