<template>
	<div
		class="MapTableMainBlock__wrapper"
		:class="{
			isEditing,
			fitMode: fitMode && totalZet <= 2,
			'MapTableMainBlock__wrapper--small': fitMode,
		}"
		:style="styleVars"
	>
		<div class="MapTableMainBlock">
			<v-tooltip bottom :open-delay="300">
				<template #activator="{ on, attrs }">
					<span class="MapTableMainBlock__name" v-bind="attrs" v-on="on">
						{{ disciplineName }}
						<br />
						<hr v-if="showLoad" />
						<span v-if="showLoad" class="MapTableMainBlock__info load">
							{{ showLoadData }}
						</span>
						<br />
						<span v-if="showForm" class="MapTableMainBlock__info">
							{{ showFormData }}
						</span>
						<!-- <span v-if="showLecture" class="MapTableMainBlock__info"> {{ showLectureData }} </span>
						<span v-if="showSrs" class="MapTableMainBlock__info"> {{ showSrsData }} </span>
						<span v-if="showPraktika" class="MapTableMainBlock__info"> {{ showPraktikaData }} </span> -->
					</span>
				</template>

				<span>{{ disciplineName }}</span>
				<br />
				<span class="MapTableMainBlock__data">{{ disciplineData }}</span>
			</v-tooltip>

			<MapTableMainBlockEditButton
				v-if="showEditButton"
				:dark-mode="needIsDarkMode"
				@click="onEdit"
			/>
		</div>
	</div>
</template>

<script>
import { mapGetters } from 'vuex'
import determinateTextColor from '@utils/determinateTextColor'
import shadeColor from '@utils/shadeColor'

import MapTableMainBlockEditButton from '@components/Map/MapTable/MapTableMainBlockEditButton.vue'
import { ModesEnum } from '@models/Maps'
// import { showLecture, showSrs, showPraktika } from '@store/modules/Map/getters'

export default {
	name: 'MapTableMainBlock',
	components: { MapTableMainBlockEditButton },

	props: {
		data: {
			type: Object,
			required: true,
		},

		isEditing: {
			type: Boolean,
			default: false,
		},

		fitMode: {
			type: Boolean,
			default: false,
		},

		height: {
			type: String,
			default: '90px',
		},

		totalZet: {
			type: Number,
			default: 0,
		},
	},

	computed: {
		...mapGetters('Map', [
			'currentMode' /* "showLecture","showSrs","showPraktika" */,
			'showForm',
			'showLoad',
		]),

		showEditButton() {
			return !this.isEditing && this.currentMode === ModesEnum.Aup
		},

		backgroundColor() {
			let color

			switch (this.currentMode) {
				case ModesEnum.View:
				case ModesEnum.Map: {
					color = this.data.group?.color
					break
				}

				case ModesEnum.Aup: {
					color = this.data.module?.color
					break
				}
			}
			return color || '#ffffff'
		},

		shadowColor() {
			return shadeColor(this.backgroundColor, -45)
		},

		needIsDarkMode() {
			return determinateTextColor(this.backgroundColor)
		},

		styleVars() {
			return {
				'--height-block': this.height,
				'--background-color': this.backgroundColor,
				'--shadow-color': this.shadowColor,
				'--text-color': this.needIsDarkMode ? '#333' : '#fff',
			}
		},

		disciplineName() {
			return this.data?.element?.discipline || ''
		},

		// showLectureData() {
		// 	let disciplineData_lecture
		// 	for (let index = 0; index < this.data?.element?.type.value.length; index++) {
		// 		switch (this.data?.element?.type.value[index].control_type_id) {
		// 			case 2:
		// 			disciplineData_lecture = this.data?.element?.type.value[index].amount
		// 				break;
		// 			default:
		// 				break;
		// 		}
		// 	}
		// 	return `Лекции: ${disciplineData_lecture || "0"} ч`|| ''
		// },

		// showSrsData() {
		// 	let disciplineData_srs
		// 	for (let index = 0; index < this.data?.element?.type.value.length; index++) {
		// 		switch (this.data?.element?.type.value[index].control_type_id) {
		// 			case 4:
		// 			disciplineData_srs = this.data?.element?.type.value[index].amount
		// 				break;
		// 			default:
		// 				break;
		// 		}
		// 	}
		// 	return `СРС: ${disciplineData_srs || "0"} ч`|| ''
		// },

		// showPraktikaData() {
		// 	let disciplineData_praktika
		// 	for (let index = 0; index < this.data?.element?.type.value.length; index++) {
		// 		switch (this.data?.element?.type.value[index].control_type_id) {
		// 			case 8:
		// 			disciplineData_praktika = this.data?.element?.type.value[index].amount
		// 				break;
		// 			default:
		// 				break;
		// 		}
		// 	}
		// 	return `Практика: ${disciplineData_praktika || "0"} ч`|| ''
		// },

		showFormData() {
			let disciplineData_form
			for (
				let index = 0;
				index < this.data?.element?.type.session.length;
				index++
			) {
				const session = this.data?.element?.type.session[index]
				const title = session.control_type_title
				if (title) {
					disciplineData_form = title
				} else {
					switch (session.control_type_id) {
						case 1:
							disciplineData_form = 'Зачет'
							break
						case 5:
							disciplineData_form = 'Экзамен'
							break
						case 8:
							disciplineData_form = 'Дифференцированный зачет'
							break
						default:
							break
					}
				}
			}
			if (disciplineData_form) {
				return `${disciplineData_form}`
			}
			return ``
		},

		// showLoadData() {
		// 	let disciplineData_load = ``
		// 	for (
		// 		let index = 0;
		// 		index < this.data?.element?.type.value.length;
		// 		index++
		// 	) {
		// 		switch (this.data?.element?.type.value[index].control_type_id) {
		// 			case 2:
		// 				disciplineData_load += 'Л' //Лекции
		// 				disciplineData_load += ': '
		// 				disciplineData_load += this.data?.element?.type.value[index].amount
		// 				break
		// 			case 3:
		// 				disciplineData_load += 'СЗ' //Семенарские занятия
		// 				disciplineData_load += ': '
		// 				disciplineData_load += this.data?.element?.type.value[index].amount
		// 				break
		// 			// case 4:
		// 			// 	disciplineData_load += 'СРС' //Самостоятельная работа студента
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			case 6:
		// 				disciplineData_load += 'ЛР' //Лабораторные работы
		// 				disciplineData_load += ': '
		// 				disciplineData_load += this.data?.element?.type.value[index].amount
		// 				break
		// 			// case 7:
		// 			// 	disciplineData_load += 'КП' //Курсовой проект
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			case 8:
		// 				disciplineData_load += 'ПЗ' //Практические занятия
		// 				disciplineData_load += ': '
		// 				disciplineData_load += this.data?.element?.type.value[index].amount
		// 				break
		// 			// case 10:
		// 			// 	disciplineData_load += 'УП' //Учебная практика
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 11:
		// 			// 	disciplineData_load += 'ПП' //Производственная практика
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 12:
		// 			// 	disciplineData_load += 'ГЭК' // Государственный экзамен
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 13:
		// 			// 	disciplineData_load += 'ПДП' //Преддипломная практика
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 14:
		// 			// 	disciplineData_load += 'ГАК'
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 15:
		// 			// 	disciplineData_load += 'ГЭК.Защита ВКР'
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 16:
		// 			// 	disciplineData_load += 'НИП' //Научно-исследовательская практика
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 17:
		// 			// 	disciplineData_load += 'СиПЗ' //Семинарские и практические занятия
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			case 18:
		// 				disciplineData_load += 'КР' //Курсовая работа
		// 				disciplineData_load += ': '
		// 				disciplineData_load += this.data?.element?.type.value[index].amount
		// 				break
		// 			// case 19:
		// 			// 	disciplineData_load += 'ПрП' //Прочая практика
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 20:
		// 			// 	disciplineData_load += 'НИР' //Научно-исследовательская работа
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 21:
		// 			// 	disciplineData_load += 'П' //Практика
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break
		// 			// case 22:
		// 			// 	disciplineData_load += 'К' //Консультации
		// 			// 	disciplineData_load += ': '
		// 			// 	disciplineData_load += this.data?.element?.type.value[index].amount
		// 			// 	break

		// 			default:
		// 				break
		// 		}
		// 		if (this.data?.element?.type.value[index].amount_type == 'hour') {
		// 			disciplineData_load += `ч, `
		// 		} else {
		// 			disciplineData_load += `нед, `
		// 		}
		// 	}
		// 	if (disciplineData_load) {
		// 		return `${disciplineData_load}`
		// 	}
		// 	return ``
		// },

		showLoadData() {
			const LOAD_LABELS = {
				2: 'Лек',
				3: 'Сем',
				6: 'Лаб',
				7: 'КП',
				8: 'Пр',
				10: 'УП',
				11: 'ПП',
				12: 'ГЭК',
				13: 'ПДП',
				14: 'ГАК',
				15: 'ГЭК.ВКР',
				16: 'НИП',
				17: 'СиПЗ',
				18: 'КР',
				19: 'ПрП',
				20: 'НИР',
				21: 'П',
				22: 'К',
			}

			let disciplineData_load = ``
			for (
				let index = 0;
				index < this.data?.element?.type.value.length;
				index++
			) {
				const type = this.data?.element?.type.value[index]
				const amount = type.amount
				const control_type_id = type.control_type_id

				if (amount > 0) {
					const suffix = type.amount_type == 'hour' ? ' ч' : ' нед.'
					const label = LOAD_LABELS[control_type_id] || control_type_id
					disciplineData_load += `${label}: ${amount}${suffix}, `
				}
			}
			// Удаление последней запятой и пробела
			if (disciplineData_load.endsWith(', ')) {
				disciplineData_load = disciplineData_load.slice(0, -2)
			}
			return disciplineData_load
		},

		disciplineData() {
			let disciplineData_lecture
			let disciplineData_srs
			let disciplineData_praktika
			for (
				let index = 0;
				index < this.data?.element?.type.value.length;
				index++
			) {
				switch (this.data?.element?.type.value[index].control_type_id) {
					case 2:
						disciplineData_lecture =
							this.data?.element?.type.value[index].amount
						break
					case 4:
						disciplineData_srs = this.data?.element?.type.value[index].amount
						break
					case 8:
						disciplineData_praktika =
							this.data?.element?.type.value[index].amount
						break

					default:
						break
				}
			}
			return (
				`Лекции: ${disciplineData_lecture || '0'} ч, СРС: ${disciplineData_srs || '0'} ч, Практика: ${disciplineData_praktika || '0'} ч.` ||
				''
			)
		},
	},

	methods: {
		onEdit() {
			this.$emit('edit', this.data.element)
		},
	},
}
</script>

<style lang="sass">
.MapTableMainBlock
    white-space: pre-wrap
    position: relative
    display: flex
    justify-content: center
    align-items: center
    width: 100%
    height: 100%
    padding: 5px
    text-align: center
    border-radius: 8px
    font-size: 100%
    font-family: "Montserrat"
    cursor: grab
    transition: box-shadow .25s ease
    background-color: var(--background-color)

    .MapTableMainBlockEditButton
        opacity: 0
        transition: opacity .25s ease

    &:hover
        .MapTableMainBlockEditButton
            opacity: 1

    &__wrapper
        transition: all 0.3s ease
        padding: 5px 0
        height: var(--height-block)

        &:not(.isEditing)
            &.fitMode:hover
                height: calc(var(--height-block) * 3)

        &.isEditing
            .MapTableMainBlock
                box-shadow: 0px 0px 0px 4px var(--shadow-color) inset
        &.isViewOnly
            .MapTableMainBlock
                cursor: default

        &--small
            .MapTableMainBlock__name
               transform: scale(.75)

    &__name
        color: var(--text-color)
        line-height: 1.5rem
        max-height: 8rem
        -webkit-box-orient: vertical
        display: block
        max-height: 100%
        display: -webkit-box
        overflow: hidden !important
        text-overflow: ellipsis
        font-weight: bold
        transition: transform .25s ease

    &__data
       max-width: 15ch
    &__info
        font-size: 80%
.load
    font-size: 70%
    font-weight: 500
</style>
