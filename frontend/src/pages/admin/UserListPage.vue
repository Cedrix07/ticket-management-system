<template>
  <q-page class="q-pa-lg q-pa-sm-xl bg-slate-50">
    <div class="flex justify-between items-center q-mb-lg">
    <div>
      <div class="text-h4 text-weight-bold text-dark q-mb-xs">
        User Management
      </div>
      <div class="text-body2 text-secondary">
        Manage access, roles, and account status.
      </div>
    </div>
    <div>
      <q-btn
        color="primary"
        icon="add"
        label="Create User"
        to="/tickets/create"
        style="border-radius: 8px; height: 40px;"
        unelevated
      />
    </div>
  </div>
  <q-card flat bordered class="bg-white q-pa-lg q-card">
    <q-input
        v-model="filters.search"
        outlined
        dense
        placeholder="Search user by name or email"
        class="q-mb-md filter-input"
        @keydown.enter="handleSearch"
        @change="handleSearch"
      >
        <template v-slot:prepend>
          <q-icon name="search" size="18px" color="secondary" />
        </template>
        <template v-if="filters.search" v-slot:append>
          <q-icon name="close" size="16px" class="cursor-pointer" @click="clearSearch"/>
        </template>
    </q-input>

    <div class="flex items-center q-gutter-sm q-mb-md">
        <!-- Role Select -->
        <q-select
          v-model="filters.role"
          :options="roleOptions"
          outlined
          dense
          emit-value
          map-options
          prefix="Role:"
          class="filter-select"
          @update:model-value="onFilterChange"
        />

        <!-- Status Select -->
        <q-select
          v-model="filters.is_active"
          :options="statusOptions"
          outlined
          dense
          emit-value
          map-options
          prefix="Status:"
          class="filter-select"
          @update:model-value="onFilterChange"
        />

        <!-- Clear Filters Button -->
        <q-btn
          flat
          dense
          no-caps
          color="secondary"
          label="Clear filters"
          class="text-caption text-weight-medium q-px-sm"
          @click="clearFilters"
        />
      </div>
      <div class="text-caption text-secondary q-mb-md">
        {{ users.length }} users · {{ activeUsersCount }} active · {{ inactiveUsersCount }} inactive
      </div>
      <q-table
        flat
        :rows="users"
        :columns="columns"
        row-key="id"
        hide-pagination
        :loading="isLoading"
        :rows-per-page-options="[0]"
        class="users-table"
      >
      <template v-slot:body-cell-is_active="props">
        <q-td :props="props">
          <StatusBadge :status="props.row.is_active ? 'active' : 'inactive'" />
        </q-td>
      </template>
      <template v-slot:body-cell-actions="props">
        <q-td :props="props">
          <q-btn flat round dense size="sm" icon="edit" color="primary">
              <q-tooltip>Edit user</q-tooltip>
          </q-btn>
          <span class="inline-block">
            <q-btn
                flat
                round
                dense
                size="sm"
                :icon="props.row.is_active ? 'block' : 'check_circle'"
                :color="props.row.is_active ? 'negative' : 'positive'"
                :disable="props.row.id === authSore.user?.id"
                @click="openToggleModal(props.row)"
                />
               <q-tooltip>
                  <span v-if="props.row.id !== authSore.user?.id">{{ props.row.is_active ? 'Deactivate User' : 'Activate User' }}</span>
                  <span v-else>
                    Your account
                  </span>
                </q-tooltip>
          </span>
        </q-td>
      </template>
      </q-table>
      <div class="flex justify-between items-center q-pt-md border-top">
        <div class="text-caption text-secondary">
          {{ paginationRangeText }}
        </div>

        <div class="flex items-center q-gutter-x-md">
          <span class="text-caption text-secondary">
            Rows per page: {{ pagination.rowsPerPage }}
          </span>
          <q-pagination
            v-model="pagination.page"
            :max="pagination.totalPages"
            direction-links
            flat
            dense
            color="primary"
            active-color="primary"
            @update:model-value="onPageChange"
          />
        </div>
      </div>
  </q-card>
  <ModalConfirmation
    v-model:isOpen="showToggleDialog"
    :loading="isToggling"
    @confirm="handleToggleStatus"
    :confirmText="targetUser?.is_active ? 'Deactivate' : 'Activate'"
    :variant="targetUser?.is_active ? 'danger' : 'success'"
    :title="`${!targetUser?.is_active ? 'Activate' : 'Deactivate'} ${targetUser?.name}`"
    :message="toggleDialogMessage"
    />
  </q-page>

</template>
<script setup>
import { api } from 'src/boot/axios';
import ModalConfirmation from 'src/components/ModalConfirmation.vue';
import StatusBadge from 'src/components/StatusBadge.vue';
import { useAuthStore } from 'src/stores/auth';
import { formatEnum } from 'src/utils/formatter';
import { computed, onMounted, reactive, ref } from 'vue';
import { useQuasar } from 'quasar';

const $q = useQuasar();
const users = ref([]);
const targetUser = ref(null);
const authSore = useAuthStore();

const showToggleDialog = ref(false);

// Loading state variables
const isLoading = ref(false);
const isToggling = ref(false);

const filters = reactive({
  search: '',
  role: '',
  is_active: null,
});

const pagination = reactive({
  page: 1,
  rowsPerPage: 8,
  total: 0,
  totalPages: 1,
});


const roleOptions = [
  { label: 'All', value: '' },
  { label: 'Admin', value: 'admin' },
  { label: 'Support Agent', value: 'support_agent' },
  { label: 'Employee', value: 'employee' },
];

const statusOptions = [
  { label: 'All', value: null },
  { label: 'Active', value: true },
  { label: 'Inactive', value: false },
];

const columns = [
  { name: 'name', label: 'Name', field: 'name', align: 'left' },
  { name: 'email', label: 'Email', field: 'email', align: 'left' },
  { name: 'role', label: 'Role', field: row => formatEnum(row.role), align: 'left' },
  { name: 'is_active', label: 'Status', field: 'is_active', align: 'left' },
  { name: 'actions', label: 'Actions', field: 'actions', align: 'center' },
];

const activeUsersCount = computed(() => {
  return users.value.filter(u => u.is_active).length;
});

const inactiveUsersCount = computed(() => {
  return users.value.filter(u => !u.is_active).length;
});

const paginationRangeText = computed(() => {
  if (!pagination.total) return '0 of 0 results';
  const start = (pagination.page - 1) * pagination.rowsPerPage + 1;
  const end = Math.min(pagination.page * pagination.rowsPerPage, pagination.total);
  return `${start}-${end} of ${pagination.total} results`;
});

const toggleDialogMessage = computed(() => {
  if(!targetUser.value) return ''
  const { name, email, role, is_active } = targetUser.value;
  if(is_active) {
    return `"${name}" (${email}) will no longer be able to sign in. Their comments and ticket history will be retained, and you can reactivate this account anytime.`
  }

  return `"${name}" (${email}) will be able to sign in again with their existing ${formatEnum(role)} access.`
})

const fetchUsers = async () => {
  isLoading.value = true;
  try {
    const params = {
      page: pagination.page,
      per_page: pagination.rowsPerPage
    };

    if(filters.search) params.search = filters.search;
    if(filters.role) params.role = filters.role;
    if(filters.is_active !== null) params.is_active = filters.is_active;

    const response = await api.get('/users', {params });
    users.value = response.data.data || [];
    pagination.total = response.data.meta?.total || 0;
    pagination.totalPages = response.data.meta?.last_page || 1;
    console.log('users data', users.value);
  } catch (error) {
    console.error('Failed to fetch users ', error);
  } finally {
    isLoading.value = false;
  }
}

// Filter Records Actions
let lastSearched = '';
const handleSearch = () => {
  const currentSearch = filters.search.trim();
  if(currentSearch === lastSearched) {
    return;
  }
  lastSearched = currentSearch;
  pagination.page = 1;
  fetchUsers();
}

const onFilterChange = () => {
  pagination.page = 1;
  fetchUsers();
};

const onPageChange = (newPage) => {
  pagination.page = newPage;
  fetchUsers();
};

const clearSearch = () => {
  filters.search = '';
  lastSearched = '';
  pagination.page = 1;
  fetchUsers();
};

const clearFilters = () => {
  filters.search = '';
  lastSearched = '';
  filters.role = '';
  filters.is_active = null;
  pagination.page = 1;
  fetchUsers();
};

const openToggleModal = (user) => {
  targetUser.value = user;
  showToggleDialog.value = true;
}

const handleToggleStatus = async () => {
  isToggling.value = true;
  try {
    await api.patch(`/users/${targetUser.value.id}/status`);
    showToggleDialog.value = false;
    $q.notify({
      type: 'positive',
      message: `${targetUser.value.name} status updated successfully.`
    });
    await fetchUsers();
  } catch(error) {
    console.error('Error updating the status', error);
     $q.notify({
      type: 'negative',
      message: error.response?.data?.message || 'Error Updating the status. Please try again later.'
    });
  } finally {
    isToggling.value = false;
  }
}

onMounted(() => {
  fetchUsers();
});
</script>
<style scoped>
.filter-input {
  max-width: 100%;
}
:deep(.tickets-table th) {
  color: #64748B;
  font-size: 12px;
  font-weight: 600;
  text-transform: capitalize;
  background-color: #F8FAFC;
}
</style>
