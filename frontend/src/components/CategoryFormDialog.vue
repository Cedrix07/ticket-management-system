<template>
<q-dialog v-model="isOpen" persistent>
  <q-card style="min-width: 380px; border-radius: 12px;">
    <q-card-section class="flex justify-between items-start">
      <div>
        <h4 class="text-h6 text-weight-bold q-mt-none q-mb-sm">
          {{ isEditMode ? 'Edit Category' : 'Create Category' }}
        </h4>
        <div class="text-subtitle1 text-secondary">
          Keep category names short and easy to recognize.
        </div>
      </div>
      <div>
        <q-btn
          flat
          dense
          color="secondary"
          no-caps
          round
          icon="close"
          class="q-py-sm q-px-md text-weight-medium float-right"
          @click="closeDialog"
          :disable="loading"
         />
      </div>
    </q-card-section>
    <q-form @submit.prevent="handleSubmit">
      <q-card-section>
        <div class="text-weight-medium text-dark q-mb-xs">Category Name *</div>
        <q-input
          v-model="form.name"
          :rules="[required('Category name')]"
          outlined
          dense
          lazy-rules
          />
          <div v-if="!isEditMode" class="text-caption text-secondary">
            New Categories are active by default and immediately available when creating a ticket.
          </div>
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
          type="submit"
          unelevated
          no-caps
          :label="isEditMode ? 'Save Changes' : 'Create Category'"
          color="primary"
          :loading="loading"
          :disable="loading"
        />
      </q-card-actions>
    </q-form>
  </q-card>
</q-dialog>
</template>
<script setup>
import { required } from 'src/utils/validation';
import { computed, reactive, watch } from 'vue';

const isOpen = defineModel('isOpen', { type: Boolean, default: false });
const props = defineProps({
  category: { type: Object, default: null },
  loading: { type: Boolean, default: false},
});

const form = reactive({
  name: ''
});

watch(isOpen, (opened) => {
  if (opened) form.name = props.category?.name || '';
});

const emit = defineEmits(['submit']);
const isEditMode = computed(() => Boolean(props.category))

function closeDialog() {
  if (props.loading) return

  isOpen.value = false
}

function handleSubmit () {
  emit('submit', { name: form.name.trim() });
}
</script>
