<template>
	<div>
		<MapRightMenuBase
			v-model="value_"
			:panel-title="'Редактирование дисциплины'"
			:show-actions="true"
			:show-confirm-popup="true"
			:is-available="isAvailable"
			:is-loading="isLoading"
			:is-valid="isValid"
			@save="onSave"
			@transitionend="onTransitionendMenu"
		>
			<template #content>
				<div class="MapRightMenu__name">
					<v-text-field
						ref="discipline"
						v-model="formService.model.discipline"
						label="Название дисциплины"
						hide-details="auto"
						:rules="disciplineRules"
						dense
						filled
						dark
					/>
				</div>

				<v-expansion-panels
					v-model="expansionsModel"
					class="MapRightMenu__expansion-wrapper"
					flat
					multiple
					hover
				>
				<MapRightMenuCipherExpansion
					ref="cipherExpansion"
					:cipher="cipher"
					@inputCipher="onInputCipher"
					@inputError="onInputError('cipher', $event)"
				/>

				<MapRightMenuValueExpansion
					ref="valueExpansion"
					:item="formModel"
					:values="values"
					@updateValue="onUpdateValue"
					@selectControlTypes="changeValues"
					@inputError="onInputError('values', $event)"
				/>

					<MapRightMenuControlExpansion
						:current-control-type-id="getControlTypeId()"
						@changeControlType="changeControlType"
					/>

					<MapRightMenuChoosingCoursework
						:current-control-type-id="getCourseworkTypeId()"
						@changeControlType="changeCourseWork"
					/>

					<MapRightMenuChatbotExpansion v-if="isAdmin" />
				</v-expansion-panels>
			</template>
		</MapRightMenuBase>
	</div>
</template>

<script>
import _ from 'lodash'
import { mapGetters, mapMutations } from 'vuex'
import MapRightMenuBase from './common/MapRightMenuBase.vue'
import MapRightMenuCipherExpansion from './MapRightMenuCipherExpansion/MapRightMenuCipherExpansion.vue'
import MapRightMenuValueExpansion from './MapRightMenuValueExpansion/MapRightMenuValueExpansion.vue'
import MapRightMenuControlExpansion from './MapRightMenuControlExpansion/MapRightMenuControlExpansion.vue'
import MapRightMenuChoosingCoursework from './MapRightMenuChoosingCoursework/MapRightMenuChoosingCoursework.vue'
import MapRightMenuChatbotExpansion from './MapRightMenuChatbotExpansion/MapRightMenuChatbotExpansion.vue'
import mapsService from '@services/Maps/MapsService'
import ToastService from '@services/ToastService'
import FormService from '@services/Form/FormService'
import permissionService from '@services/auth/PermissionService'

export default {
	name: 'MapRightMenu',

	components: {
		MapRightMenuBase,
		MapRightMenuCipherExpansion,
		MapRightMenuValueExpansion,
		MapRightMenuControlExpansion,
		MapRightMenuChoosingCoursework,
		MapRightMenuChatbotExpansion,
	},

	props: {
		value: {
			type: Boolean,
			required: false,
			default: false,
		},
		itemId: {
			type: Number,
			required: false,
			default: null,
		},
	},

	data() {
		return {
			formService: null,
			mapsService,
			expansionsModel: [],

			errorExpansions: {
				cipher: {
					value: false,
					label: 'Шифр',
				},
				values: {
					value: false,
					label: 'Настройка объема',
				},
			},

			disciplineRules: [
				v => !!v || 'Это поле является обязательным',
				v =>
					(v && v.length < 120) ||
					'Название дисциплины не может превышать 120 символов',
			],
		}
	},

	watch: {
		itemId() {
			this.initRightMenu()
		},
	},

	computed: {
		...mapGetters('Map', ['rightMenuEditWidth', 'rightMenuSettingsModel']),
		...mapMutations('Map', [
			'setRightMenuEditModel',
			'setRightMenuSettingsModel',
		]),

		isLoading() {
			return mapsService.isLoadingSaveMapList
		},

		item() {
			return _.cloneDeep(mapsService.getMapItemById(this.itemId))
		},

		currentControlTypeId() {
			if (!this.formService.model?.type?.session) return null

			return this.formService.model.type.session.find(el =>
				this.mapsService.controlTypes.value.some(
					_el => el.control_type_id === _el.id,
				),
			)
		},

		formModel() {
			return this.formService.model
		},

		values() {
			return this.formModel?.type?.value
		},

		isEdited() {
			return this.formService.hasDiffs()
		},

		isValid() {
			return Object.values(this.errorExpansions).every(
				errorState => !errorState.value,
			)
		},

		isAvailable() {
			return this.isValid && this.isEdited
		},

		cipher() {
			if (!this.formService?.model?.shifr_new)
				return {
					block: '',
					part: '',
					module: '',
					discipline: '',
				}

			return {
				block: this.formService.model.shifr_new.block,
				part: this.formService.model.shifr_new.part,
				module: this.formService.model.shifr_new.module,
				discipline: this.formService.model.shifr_new.discipline,
			}
		},

		value_: {
			get() {
				return this.value
			},
			set(value) {
				this.$emit('input', value)
				this.$store.commit('Map/setRightMenuEditModel', value)
				if (value) {
					this.$store.commit('Map/setRightMenuSettingsModel', false)
				}
			},
		},

		sessionControlTypeId() {
			if (!this.formService?.model?.type?.session) {
				return null
			}

			const sessionItem = this.formService.model.type.session[0]
			return sessionItem ? sessionItem.control_type_id : null
		},

		isAdmin() {
			return permissionService.isRootAdmin()
		},
	},

	created() {
		this.formService = new FormService()
		document.addEventListener('keydown', this.handleEscKey)
	},

	beforeDestroy() {
		document.removeEventListener('keydown', this.handleEscKey)
	},

	methods: {
		async fetchAllowControlTypes() {
			if (!this.item || !this.item.id) return

			try {
				await mapsService.fetchAllControlTypes()

				if (!this.formService.model.allow_control_types) {
					const defaultAllowedTypes = mapsService.controlTypes.value
						.filter(el => !el.is_control)
						.map(el => el.id)

					this.formService.setProperty(
						'allow_control_types',
						defaultAllowedTypes,
					)
					console.log('Set default allow_control_types:', defaultAllowedTypes)
				}
			} catch (error) {
				console.error('Error fetching control types:', error)
			}
		},

		// Этот метод используется для изменения обычных типов контроля
		changeControlType(value) {
			if (!this.formService.model.type) {
				this.formService.setProperty('type', { session: [], value: [] })
			}

			if (!this.formService.model.type.session) {
				this.formService.setProperty('type.session', [])
			}

			// Находим тип контроля
			const selectedControl = this.mapsService.controlTypes.value.find(
				el => el.id === value && el.is_control && !el.is_course,
			)

			// Если не найден обычный контроль или значение равно null
			if (!selectedControl && value !== null) return

			// Получаем текущие элементы сессии
			const sessionItems = this.formService.model.type.session || []

			// Находим текущий элемент обычного контроля (не курсовой)
			const regularControlIndex = sessionItems.findIndex(item => {
				const type = this.mapsService.controlTypes.value.find(
					t => t.id === item.control_type_id,
				)
				return type && type.is_control && !type.is_course
			})

			if (regularControlIndex > -1) {
				// Обновляем существующий элемент обычного контроля
				if (value === null) {
					// Удаляем контроль, если значение равно null
					const newSession = [...sessionItems]
					newSession.splice(regularControlIndex, 1)
					this.formService.setProperty('type.session', newSession)
				} else {
					// Обновляем существующий контроль
					this.formService.setProperty(
						`type.session[${regularControlIndex}].control_type_id`,
						value,
					)
				}
			} else if (value !== null) {
				// Добавляем новый обычный контроль, если значение не null
				const newSessionItem = {
					control_type_id: value,
					type: 'control',
					amount: 0,
					amount_type: 'hour',
				}

				this.formService.setProperty('type.session', [
					...sessionItems,
					newSessionItem,
				])
			}
		},

		// Этот метод используется для изменения типов курсовых работ
		changeCourseWork(value) {
			if (!this.formService.model.type) {
				this.formService.setProperty('type', { session: [], value: [] })
			}

			if (!this.formService.model.type.session) {
				this.formService.setProperty('type.session', [])
			}

			// Находим тип курсовой работы
			const selectedCourse = this.mapsService.controlTypes.value.find(
				el => el.id === value && el.is_course,
			)

			// Если не найден тип курсовой работы и значение не null
			if (!selectedCourse && value !== null) return

			// Получаем текущие элементы сессии
			const sessionItems = this.formService.model.type.session || []

			// Находим текущий элемент курсовой работы
			const courseWorkIndex = sessionItems.findIndex(item => {
				const type = this.mapsService.controlTypes.value.find(
					t => t.id === item.control_type_id,
				)
				return type && type.is_course
			})

			if (courseWorkIndex > -1) {
				// Обновляем существующий элемент курсовой работы
				if (value === null) {
					// Удаляем курсовую работу, если значение равно null
					const newSession = [...sessionItems]
					newSession.splice(courseWorkIndex, 1)
					this.formService.setProperty('type.session', newSession)
				} else {
					// Обновляем существующую курсовую работу
					this.formService.setProperty(
						`type.session[${courseWorkIndex}].control_type_id`,
						value,
					)
					this.formService.setProperty(
						`type.session[${courseWorkIndex}].type`,
						'course',
					)
				}
			} else if (value !== null) {
				// Добавляем новую курсовую работу, если значение не null
				const newSessionItem = {
					control_type_id: value,
					type: 'course',
					amount: 0,
					amount_type: 'hour',
				}

				this.formService.setProperty('type.session', [
					...sessionItems,
					newSessionItem,
				])
			}
		},

		initRightMenu() {
			if (!this.item) return

			console.log('Original item:', this.item)
			const item = _.cloneDeep(this.item)

			if (!item.type) {
				item.type = {
					value: [],
					session: [],
				}
			} else {
				if (!item.type.session) {
					item.type.session = []
				}

				// Исправляем поле типа для курсовых работ, если необходимо
				if (item.type.session && item.type.session.length > 0) {
					item.type.session = item.type.session.map(sessionItem => {
						const controlType = this.mapsService.controlTypes.value.find(
							t => t.id === sessionItem.control_type_id,
						)

						// Если это курсовая работа, но имеет type: "control", исправляем
						if (
							controlType &&
							controlType.is_course &&
							sessionItem.type === 'control'
						) {
							return { ...sessionItem, type: 'course' }
						}

						return sessionItem
					})
				}

				// Удаляем любые элементы курсовых работ из массива значений
				if (item.type.value && item.type.value.length > 0) {
					item.type.value = item.type.value.filter(valueItem => {
						const controlType = this.mapsService.controlTypes.value.find(
							t => t.id === valueItem.control_type_id,
						)

						return !(controlType && controlType.is_course)
					})
				}

				item.type.value = this.sortValues(item.type.value)
			}

			if (this.item.allow_control_types) {
				item.allow_control_types = this.item.allow_control_types
			}

			this.formService.init(item)

			// Загружаем разрешенные типы контроля после инициализации формы
			this.fetchAllowControlTypes()
		},

		sortValues(values) {
			return [...values].sort(a => {
				if (a.control_type_id === 4) return -1
				return 1
			})
		},

		onUpdateValue({ index, value }) {
			const dif = value.amount - this.formModel.type.value[index].amount
			const indexSRS = this.formModel.type.value.findIndex(
				el => el.control_type_id === 4,
			)
			const valueSRS = this.formModel.type.value[indexSRS]
			this.formService.setProperty(
				`type.value[${indexSRS}].amount`,
				Math.max(valueSRS.amount - dif, 0),
			)

			this.formService.setProperty(`type.value[${index}]`, value)
		},

		changeValues(values) {
			// Фильтруем любые элементы курсовых работ, которые могли быть включены
			const filteredValues = values.filter(item => {
				const controlType = this.mapsService.controlTypes.value.find(
					t => t.id === item.control_type_id,
				)

				return !(controlType && controlType.is_course)
			})

			// Сортируем и устанавливаем отфильтрованные значения
			this.formService.setProperty(
				`type.value`,
				this.sortValues(filteredValues),
			)
		},

		onInputCipher({ cipherStr, cipher }) {
			this.formService.setProperty('shifr', cipherStr)
			this.formService.setProperty('shifr_new', {
				...cipher,
				shifr: cipherStr,
			})
		},

		async onSave() {
			if (!this.validateForm()) {
				ToastService.showError('Пожалуйста, исправьте ошибки валидации перед сохранением.')
				return
			}

			this.formService.setProperty(`id_block`, this.formModel.shifr_new.block)
			this.formService.setProperty(`id_parts`, this.formModel.shifr_new.part)

			// Очищаем все элементы курсовых работ из массива значений
			this.cleanUpValues()

			const res = await mapsService.editMapItem(
				mapsService.aupCode,
				this.item,
				this.formModel,
			)

			if (res) {
				ToastService.showSuccess('Карта успешно сохранена.')
				this.value_ = false
			} else {
				ToastService.showError('Произошла ошибка при сохранении карты.')
			}

			return res
		},

		validateForm() {
			const disciplineValid = this.$refs.discipline?.validate() ?? true
			const cipherValid = this.$refs.cipherExpansion?.validate() ?? true
			const valueFormValid = this.$refs.valueExpansion?.validate() ?? true

			this.onInputError('cipher', !cipherValid)
			this.onInputError('values', !valueFormValid)

			return disciplineValid && cipherValid && valueFormValid
		},

		onInputError(type, value) {
			this.errorExpansions[type].value = value
		},

		onTransitionendMenu() {
			if (!this.value) {
				this.expansionsModel = []
			}
		},

		getControlTypeId() {
			if (!this.formService?.model?.type?.session) {
				return null
			}

			// Находим элемент обычного контроля (не курсовой)
			const controlItem = this.formService.model.type.session.find(item => {
				const type = this.mapsService.controlTypes.value.find(
					t => t.id === item.control_type_id,
				)
				return type && type.is_control && !type.is_course
			})

			return controlItem ? controlItem.control_type_id : null
		},

		getCourseworkTypeId() {
			if (!this.formService?.model?.type?.session) {
				return null
			}

			// Находим элемент курсовой работы
			const courseItem = this.formService.model.type.session.find(item => {
				const type = this.mapsService.controlTypes.value.find(
					t => t.id === item.control_type_id,
				)
				return type && type.is_course
			})

			return courseItem ? courseItem.control_type_id : null
		},

		// Этот метод гарантирует, что курсовые работы не попадут в массив значений при сохранении
		cleanUpValues() {
			if (!this.formService?.model?.type?.value) return

			// Фильтруем любые элементы курсовых работ из массива значений
			const valueItems = this.formService.model.type.value.filter(item => {
				const type = this.mapsService.controlTypes.value.find(
					t => t.id === item.control_type_id,
				)
				return !(type && type.is_course)
			})

			// Обновляем только если есть отличия
			if (valueItems.length !== this.formService.model.type.value.length) {
				this.formService.setProperty('type.value', valueItems)
			}
		},
	},
}
</script>

<style lang="sass">
.MapRightMenu
    &__name
        margin-bottom: 8px

    &__expansion-wrapper
        margin-top: 8px
</style>
