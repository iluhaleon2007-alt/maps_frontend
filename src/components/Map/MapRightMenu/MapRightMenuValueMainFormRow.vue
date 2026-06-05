<template>
	<div class="MapRightMenuValueMainFormRow">
		<div class="MapRightMenuValueMainFormRow__header">
			<div class="MapRightMenuValueMainFormRow__label">
				{{ getControlTypesLabel(item.control_type_id) }}
			</div>

			<div
				v-if="isIndependentWork"
				class="MapRightMenuValueMainFormRow__hint-independent"
			>
				<div
					v-if="isIndependentWork"
					class="MapRightMenuValueMainFormRow__hint-independent"
				>
					<MHint :top="false" max-width="200px" bottom>
						<div>
							Настройка значений у этого поля ограничена. Остаток суммы будет
							автоматически назначаться в СРС Настройка значений у этого поля
							ограничена. Остаток суммы будет автоматически назначаться в СРС
						</div>
					</MHint>
				</div>
			</div>

			<div class="MapRightMenuValueMainFormRow__input-row">
				<v-text-field
					ref="hours"
					:value="item.amount"
					:rules="rules"
					:disabled="isIndependentWork"
					:label="isWeekAmount ? 'Недели' : 'Часы'"
					type="number"
					:hide-details="'auto'"
					dense
					filled
					dark
					:class="{ highlight: highlightHours }"
					@input="onInputHours(index, $event)"
				/>

				<v-text-field
					ref="zet"
					:value="zet"
					:rules="rules"
					:disabled="isIndependentWork"
					label="ЗЕТ"
					:min="1"
					:max="10"
					type="number"
					:hide-details="'auto'"
					dense
					filled
					dark
					:class="{ highlight: highlightZet }"
					@input="onInputZet"
				/>
			</div>

			<v-checkbox
				v-if="!isIndependentWork"
				:input-value="isWeekAmount"
				:disabled="isIndependentWork"
				class="MapRightMenuValueMainFormRow__week-checkbox"
				hide-details
				dense
				@change="onUpdateUnitOfMeasurement(index)"
			>
				<template #label>
					<div class="MapRightMenuValueMainFormRow__week-checkbox-label">
						Измерять в неделях
					</div>
				</template>
			</v-checkbox>
		</div>
	</div>
</template>

<script>
import MHint from '@components/common/MHint.vue'

import { ValueAmountTypeEnum } from '@models/Maps/IMapItemValueRaw'
import MapsService from '@services/Maps/MapsService'

export default {
	name: 'MapRightMenuValueMainFormRow',
	components: { MHint },

	props: {
		item: {
			type: Object,
			default: () => ({}),
		},

		index: {
			type: Number,
			default: null,
		},
	},

	data: () => ({
		MapsService,
		highlightHours: false,
		highlightZet: false,
		rules: [
			v => !!String(v).length || 'Значение должно быть числом',
			v => +v >= 0 || 'Значение должно быть неотрицательным',
		],
	}),

	computed: {
		getControlTypesLabel() {
			return control_id => {
				return this.MapsService.controlTypes.value.find(
					item => item.id === control_id,
				)?.name
			}
		},

		hours() {
			return this.item.amount
		},

		zet: {
			set(newZet) {
				const hours = this.MapsService.convertZetToHours(
					newZet,
					this.unitOfMeasurement,
				)
				this.onInputHours(this.index, hours)
			},

			get() {
				let amount = this.item.amount

				return this.MapsService.convertHoursToZet(
					amount,
					this.unitOfMeasurement,
				)
			},
		},

		unitOfMeasurement() {
			return this.item.amount_type
		},

		isIndependentWork() {
			return this.item.control_type_id === 4
		},

		isWeekAmount() {
			return this.unitOfMeasurement === ValueAmountTypeEnum.WEEK
		},
	},

	watch: {
		hours(newVal, oldVal) {
			if (this.item && newVal !== oldVal) {
				this.highlightHours = true
				this.highlightHours = true
				setTimeout(() => {
					this.highlightHours = false
				}, 3000) // сбрасываем через 3 секунды
			}
		},
		zet(newVal, oldVal) {
			if (this.item && newVal !== oldVal) {
				this.highlightZet = true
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
		onInputHours(index, hours) {
			const value = Object.assign(this.item, {
				amount: +hours,
			})

			this.$emit('updateValue', { index, value })
		},

		onInputZet(value) {
			this.zet = value
		},

		validate() {
			const hoursValid = this.$refs.hours.validate()
			const zetValid = this.$refs.zet.validate()
			return hoursValid && zetValid
		},

		onUpdateUnitOfMeasurement(index) {
			this.$emit('updateUnitOfMeasurement', { index })
		},
	},
}
</script>

<style lang="sass">
.MapRightMenuValueMainFormRow
	&__header
		display: flex
		align-items: center
		flex-wrap: wrap

	&__hint-independent
		display: flex
		align-items: center
		margin-left: 8px
		margin-bottom: 2px

	&__label
		font-size: 16px

	&__input-row
		margin-top: 4px
		display: grid
		grid-template-columns: 1fr 1fr
		grid-template-rows: 1fr
		gap: 8px

	&__week-checkbox
		margin-top: 0

	&__week-checkbox-label
		font-size: 14px

	.highlight
		border: 2px solid #FFD700
</style>
