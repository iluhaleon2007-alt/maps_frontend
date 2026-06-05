<template>
	<div class="MapRightMenuValueSumForm">
		<div class="MapRightMenuValueSumForm__label">{{ label }}</div>

		<div class="MapRightMenuValueSumForm__row">
			<v-text-field
				ref="hours"
				:value="Math.max(sumHours, 0)"
				:rules="rules"
				:disabled="disabled"
				label="Часы"
				type="number"
				hide-details="auto"
				dense
				filled
				dark
				:class="{ highlight: highlightHours }"
				@input="onInput($event, 'hours')"
			/>

			<v-text-field
				ref="zet"
				:value="sumZet"
				:rules="rules"
				:disabled="disabled"
				label="ЗЕТ"
				type="number"
				hide-details="auto"
				dense
				filled
				dark
				:class="{ highlight: highlightZet }"
				@input="onInput($event, 'zet')"
			/>
		</div>
	</div>
</template>

<script>
import MapsService from '@services/Maps/MapsService'

export default {
	name: 'MapRightMenuValueSumForm',

	props: {
		label: {
			type: String,
			default: 'Сумма',
		},

		values: {
			type: Array,
			default: () => [],
		},

		item: {
			type: Object,
			default: () => ({}),
		},

		withoutIndependentWork: {
			type: Boolean,
			default: false,
		},
	},

	data: () => ({
		MapsService,
		highlightHours: false,
		highlightZet: false,
	}),

	computed: {
		independentWorkValue() {
			return this.values.find(value => value.control_type_id === 4)
		},

		hasIndependentWorkValue() {
			return !!this.independentWorkValue
		},

		residualHours() {
			return this.independentWorkValue?.amount
		},

		sumHours() {
			return this.getSumHours(this.item, this.withoutIndependentWork)
		},

		sumZet() {
			return this.MapsService.convertHoursToZet(this.sumHours)
		},

		disabled() {
			return !this.independentWorkValue || this.withoutIndependentWork
		},

		rules() {
			return [
				v => !!String(v).length || 'Значение должно быть числом',
				v => +v >= 0 || 'Значение должно быть неотрицательным',
			]
		},
	},

	watch: {
		sumHours(newVal, oldVal) {
			if (this.item && newVal !== oldVal) {
				this.highlightHours = true
				setTimeout(() => {
					this.highlightHours = false
				}, 3000) // сбрасываем через 3 секунды
			}
		},
		sumZet(newVal, oldVal) {
			if (this.item && newVal !== oldVal) {
				this.highlightZet = true
				setTimeout(() => {
					this.highlightZet = false
				}, 3000) // сбрасываем через 3 секунды
			}
		},
		item() {
			this.highlightHours = false
			this.highlightZet = false
		},
	},

	methods: {
		getSumHours(item, withoutIndependentWork) {
			return this.MapsService.getSumLoadsByItem(item, withoutIndependentWork)
		},

		onInput(value, type) {
			if (type === 'zet') value = this.MapsService.convertZetToHours(value)

			let hours = value - this.getSumHours(this.item, true)

			this.$emit('input', hours)
		},

		validate() {
			const hoursValid = this.$refs.hours.validate()
			const zetValid = this.$refs.zet.validate()
			return hoursValid && zetValid
		},
	},
}
</script>

<style lang="sass">
.MapRightMenuValueSumForm
	&__row
		margin-top: 4px
		display: grid
		grid-template-columns: 1fr 1fr
		grid-template-rows: 1fr
		gap: 8px

	&__label
		font-size: 16px

	.highlight
		border: 2px solid #FFD700
</style>
