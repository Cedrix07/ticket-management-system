<template>
  <q-dialog v-model="isOpen" persistent>
    <q-card style="min-width: 380px; border-radius: 12px;">
      <q-card-section :class="[variantConfig.bg, variantConfig.text, 'row items-center q-gutter-x-sm text-h6']">
       <q-icon :name="variantConfig.icon" size="24px" />
       <span>{{ title }}</span>
      </q-card-section>

      <q-card-section>
        {{ message }}
      </q-card-section>

      <q-card-actions align="right">
        <q-btn
          flat
          no-caps
          label="Cancel"
          color="grey-7"
          @click="closeDialog"
          :disable="loading"
        />
        <q-btn
          unelevated
          no-caps
          :label="confirmText"
          :color="variantConfig.btnColor"
          :loading="loading"
          :disable="loading"
          @click="confirmAction"
        />
      </q-card-actions>
    </q-card>
  </q-dialog>
</template>
<script setup>
import { computed } from 'vue';
const isOpen = defineModel('isOpen', { type: Boolean, default: false });
const props = defineProps({
  title: {
    type: String,
    required: true
  },
  message: {
    type: String,
    required: true
  },
  confirmText: {
    type: String,
    default: 'Confirm'
  },
  variant: {
    type: String,
    default: 'primary'
  },
  loading: {
    type: Boolean,
    default: false
  }
});

const emit = defineEmits(['confirm']);
const variantMap = {
  danger:  { bg: 'bg-red-1',   text: 'text-negative', icon: 'warning_amber', btnColor: 'negative' },
  warning: { bg: 'bg-amber-1', text: 'text-warning',  icon: 'error_outline', btnColor: 'warning' },
  success: { bg: 'bg-green-1', text: 'text-positive', icon: 'check_circle',  btnColor: 'positive' },
  primary: { bg: 'bg-blue-1',  text: 'text-primary',  icon: 'info',          btnColor: 'primary' },
};
const variantConfig = computed(() => variantMap[props.variant] || variantMap.primary);
function closeDialog() {
  if (props.loading) return

  isOpen.value = false
}

function confirmAction() {
  emit('confirm')
}
</script>
