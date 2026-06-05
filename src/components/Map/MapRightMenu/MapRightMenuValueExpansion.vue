<template>
	<MapRightMenuExpansion class="MapRightMenuValueExpansion">
		<template #header>
			<div class="MapRightMenuValueExpansion__header">
				<div class="MapRightMenuValueExpansion__label">Настройка объема</div>

				<v-icon v-if="!isValid" size="24" dark color="red" text-color="white">
					mdi-alert-circle
				</v-icon>
			</div>
		</template>

		<v-form
			ref="form"
			v-model="isValid"
			class="MapRightMenuValueExpansion__content"
		>
			<div class="MapRightMenuValueExpansion__values-wrapper">
				<MapRightMenuValueMainForm
					ref="mainForm"
					:values="values"
					@updateValue="onUpdateValue"
					@updateUnitOfMeasurement="onUpdateUnitOfMeasurement"
				/>

				<v-divider dark class="MapRightMenu__divider" />

				<div class="MapRightMenuValueExpansion__sum-wrapper">
					<MapRightMenuValueSumForm
						v-if="hasIndependentWorkValue"
						ref="sumForm"
						label="Сумма"
						:values="values"
						:item="item"
						@input="onInputSums"
					/>

					<MapRightMenuValueSumForm
						ref="sumFormNoSrs"
						:label="hasIndependentWorkValue ? 'Сумма без СРС' : 'Сумма'"
						:values="values"
						:item="item"
						without-independent-work
					/>
				</div>

				<MapRightMenuValueLoadForm
					:values="values"
					:allow-control-types="item.allow_control_types"
					@selectControlTypes="onSelectControlTypes"
				/>
			</div>
		</v-form>
	</MapRightMenuExpansion>
</template>

<script>
import MapRightMenuExpansion from '@components/Map/MapRightMenu/common/MapRightMenuExpansion.vue'
import MapRightMenuValueMainForm from './MapRightMenuValueMainForm/MapRightMenuValueMainForm.vue'
import MapRightMenuValueSumForm from './MapRightMenuValueSumForm.vue'
import MapRightMenuValueLoadForm from './MapRightMenuValueLoadForm.vue'

import MapsService from '@services/Maps/MapsService'

export default {
	name: 'MapRightMenuValueExpansion',
	components: {
		MapRightMenuExpansion,
		MapRightMenuValueMainForm,
		MapRightMenuValueSumForm,
		MapRightMenuValueLoadForm,
	},

	props: {
		values: {
			type: Array,
			default: () => [],
		},

		item: {
			type: Object,
			default: () => ({}),
		},
	},

	data: () => ({
		MapsService,

		isValid: true,
	}),

	computed: {
		independentWorkValue() {
			return this.values.find(value => value.control_type_id === 4)
		},

		hasIndependentWorkValue() {
			return !!this.independentWorkValue
		},
	},

	methods: {
		onUpdateValue({ index, value }) {
			this.$emit('updateValue', { index, value })
		},

		onSelectControlTypes(values) {
			this.$emit('selectControlTypes', values)
		},

		onUpdateUnitOfMeasurement(data) {
			this.$emit('updateUnitOfMeasurement', data)
		},

		onInputSums(hours) {
			/* control_type_id 4 === 'СРС' */
			const independentWorkValueIndex = this.values.findIndex(
				value => value.control_type_id === 4,
			)
			const independentWorkValue = this.values[independentWorkValueIndex]

			/* Изменяем СРС, добавляя к нему лишний остаток от суммы */
			this.onUpdateValue({
				index: independentWorkValueIndex,
				value: Object.assign(independentWorkValue, { amount: hours }),
			})
		},

		validate() {
			const formValid = this.$refs.form.validate()
			const mainFormValid = this.$refs.mainForm?.validate() ?? true
			const sumFormValid = this.$refs.sumForm?.validate() ?? true
			const sumFormNoSrsValid = this.$refs.sumFormNoSrs?.validate() ?? true

			const isValid = formValid && mainFormValid && sumFormValid && sumFormNoSrsValid
			this.$emit('inputError', !isValid)
			return isValid
		},
	},
}
</script>

<style lang="sass">
.MapRightMenuValueExpansion
    &__header
        display: flex
        align-items: center
        justify-content: space-between
        margin-right: 8px

    &__sum-wrapper
        margin: 12px 0
        display: flex
        flex-direction: column
        gap: 12px
</style>
