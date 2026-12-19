<template>
  <q-page class="q-pa-lg q-pa-sm-xl bg-slate-50">
    <div class="flex justify-between items-center q-mb-sm">
      <div>
        <h4 class="text-h4 text-weight-bold q-mb-sm q-mt-none">Categories</h4>
        <p class="text-subtitle1 text-secondary">Manage ticket categories.</p>
      </div>
      <div>
        <q-btn
          dense
          color="primary"
          icon="add"
          label="Add Category"
          style="border-radius: 8px; height: 40px;"
          unelevated
          class="q-py-sm q-px-md text-weight-medium float-right"
          @click="openFormDialog()"
         />
      </div>
    </div>

    <q-card flat bordered class="bg-white q-pa-lg q-card">
      <div class="row q-col-gutter-x-sm q-mb-md">
        <div class="col-12 col-md-9 col-lg-10">
          <q-input
            v-model="filters.search"
            outlined
            dense
            placeholder="Search categories"
            class="q-mb-md filter-input"
          >
            <template v-slot:prepend>
              <q-icon name="search" size="18px" color="secondary" />
            </template>
            <template v-if="filters.search" v-slot:append>
              <q-icon name="close" size="16px" class="cursor-pointer" @click="filters.search = ''"/>
            </template>
          </q-input>
        </div>
         <div class="col-12 col-md-3 col-lg-2">
           <q-select
              v-model="filters.status"
              :options="statusOptions"
              outlined
              dense
              emit-value
              map-options
              prefix="Status:"
              class="filter-select"
            />
         </div>
      </div>
      <q-table
        flat
        :rows="filteredCategories"
        :columns="columns"
        row-key="id"
        hide-pagination
        :pagination="{ rowsPerPage: 0 }"
        :loading="isLoading"
       >
       <!-- Status Badge -->
        <template v-slot:body-cell-is_active="props">
          <q-td :props="props">
            <StatusBadge
              :status="props.row.is_active ? 'active' : 'inactive'"
            />
           </q-td>
        </template>

        <template v-slot:body-cell-actions="props">
          <q-td :props="props">
            <q-btn flat round dense size="sm" icon="edit" color="primary" @click="openFormDialog(props.row)">
              <q-tooltip>Edit category</q-tooltip>
            </q-btn>
            <q-btn
              flat
              round
              dense
              size="sm"
              :icon="props.row.is_active ? 'block' : 'check_circle'"
              :color="props.row.is_active ? 'negative' : 'positive'"
              @click="openToggleModal(props.row)">
              <q-tooltip>
                {{ props.row.is_active ? 'Deactivate Category' : 'Activate Category' }}
              </q-tooltip>
            </q-btn>
          </q-td>
        </template>
        <template #bottom>
          <div class="text-caption text-secondary">
            {{ categories.length }} categories · {{ activeCount }} active · {{ inactiveCount }} inactive
          </div>
        </template>
       </q-table>
    </q-card>
    <ModalConfirmation
      v-model:isOpen="showToggleDialog"
      :loading="isToggling"
      @confirm="handleToggleStatus"
      :confirmText="targetCategory?.is_active ? 'Deactivate' : 'Activate'"
      :variant="targetCategory?.is_active ? 'danger' : 'success'"
      :title="`${!targetCategory?.is_active ? 'Activate' : 'Deactivate'} ${targetCategory?.name}`"
      :message="toggleDialogMessage"
      />
      <CategoryFormDialog
        v-model:isOpen="showFormDialog"
        :category="targetCategory"
        :loading="isSaving"
        @submit="handleSaveCategory"
      />
  </q-page>
</template>
<script setup>
import { api } from 'src/boot/axios';
import ModalConfirmation from 'src/components/ModalConfirmation.vue';
import StatusBadge from 'src/components/StatusBadge.vue';
import { computed, onMounted, reactive, ref } from 'vue';
import { useQuasar } from 'quasar';
import CategoryFormDialog from 'src/components/CategoryFormDialog.vue';

const $q = useQuasar();

const categories = ref([]);

// Form variables
const showToggleDialog = ref(false);
const showFormDialog = ref(false);
const targetCategory = ref(null);

// Loading state variables
const isToggling = ref(false);
const isLoading = ref(false);
const isSaving =ref(false);

const statusOptions = [
  { label: 'All', value: null },
  { label: 'Active', value: true },
  { label: 'Inactive', value: false }
];

const filters = reactive({
  search: '',
  status: null,
});

const columns = [
  { name: 'name', label: 'Category Name', align: 'left', field: row => row.name },
  {
    name: 'is_active',
    label: 'Status',
    align: 'left',
    field: row => row.is_active,
    format: val => (val ? 'Active' : 'Inactive')
  },
  { name: 'tickets_count', label: 'Tickets', align: 'left', field: row => row.tickets_count },
  { name: 'actions', label: 'Actions', align: 'center' }
];

const filteredCategories = computed(() => {
  let filtered = categories.value;

  if (filters.search) {
    const searchLower = filters.search.toLowerCase();
    filtered = filtered.filter(category =>
      category.name.toLowerCase().includes(searchLower)
    );
  }

  if (filters.status !== null) {
    filtered = filtered.filter(category => category.is_active === filters.status);
  }

  return filtered;
});

const toggleDialogMessage = computed(() => {
  if(!targetCategory.value) return ''
  const {name, tickets_count, is_active } = targetCategory.value;

  if(is_active) {
    return `${tickets_count} tickets will keep the "${name}" category and their full history. You can reactivate it anytime.`;
  }
  return `"${name}" will become available again for new tickets. Existing tickets (${tickets_count}) remain unaffected.`;
});

const activeCount = computed(() => {
  return categories.value.filter(c => c.is_active).length;
});

const inactiveCount = computed(() => {
  return categories.value.filter(c => !c.is_active).length;
});

// Actions
const fetchCategories = async () => {
  isLoading.value = true;
  try {
    const response = await api.get('/ticket-categories');
    categories.value = response.data.data || [];
  } catch (error) {
    console.error('Error fetching categories:', error);
    $q.notify({
      type: 'negative',
      message: 'Error Fetching categories. Please try again.'
    });
  } finally {
    isLoading.value = false;
  }
};

const openToggleModal = (category) => {
  targetCategory.value = category;
  showToggleDialog.value = true;
}
const openFormDialog = (category = null) => {
  targetCategory.value = category;
  showFormDialog.value = true;
}

const handleToggleStatus = async () => {
  isToggling.value = true;
  try {
    await api.patch(`/ticket-categories/${targetCategory.value.id}/status`);
    showToggleDialog.value = false;
    $q.notify({
      type: 'positive',
      message: `${targetCategory.value.name} status updated successfully.`
    })
    await fetchCategories();
  } catch(err) {
    console.error('Error updating the status', err);
    $q.notify({
      type: 'negative',
      message: 'Error Updating the status. Please try again later.'
    });
  } finally {
    isToggling.value = false;
  }
}

const handleSaveCategory = async (payload) => {
  isSaving.value = true;
  const isEdit = Boolean(targetCategory.value);

  try {
    if (isEdit) {
      await api.put(`/ticket-categories/${targetCategory.value.id}`, payload);
    } else {
      await api.post('/ticket-categories', payload);
    }

    $q.notify({
      type: 'positive',
      message: `Category ${isEdit ? 'updated' : 'created'} successfully.`
    });

    showFormDialog.value = false;
    await fetchCategories();
  } catch(error) {
    console.error(`Failed to ${isEdit ? 'update' : 'create'} category`);
    $q.notify({
      type: 'negative',
      message: error.response?.data?.message || `Failed to ${isEdit ? 'update' : 'create'} category. Please try again.`
    });
  } finally {
    isSaving.value = false;
  }
}

onMounted(() => {
  fetchCategories();
});

</script>
<style scoped>
.filter-select {
  min-width: 130px;
}

:deep(.filter-select .q-field__prefix) {
  color: #64748B;
  font-weight: 500;
  font-size: 13px;
  padding-right: 4px;
}
</style>
