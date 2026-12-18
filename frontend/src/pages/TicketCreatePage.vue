<template>
  <q-page class="q-pa-lg q-pa-sm-xl bg-slate-50">
    <div class="row q-mb-md">
      <div class="col-12">
        <router-link :to="{ name: 'tickets' }" class="navigation-back text-primary">
          <q-btn flat round dense color="primary">
            <q-icon name="arrow_back"/>
          </q-btn>
          Back to my Tickets
        </router-link>
      </div>
      <div class="col-12">
        <h4 class="text-h4 text-weight-bold q-mb-sm">Create New Ticket</h4>
        <p class="text-subtitle1 text-secondary">Tell us what is happening so the right team can help.</p>
      </div>
    </div>
    <div class="row q-col-gutter-md">
      <!-- Left column -->
       <div class="col-12 col-md-8">
        <q-card flat bordered class="bg-white q-pa-lg q-card">
          <!-- Server Error Alert Banner -->
            <AlertBanner
              v-if="errorMessage"
              type="negative"
              title="Check the highlighted fields and try again."
              :message="errorMessage"
              @dismiss="errorMessage = ''"
            />
          <div class="text-h6 text-weight-bold">Ticket Details</div>
          <p class="text-subtitle1 text-secondary q-my-lg">Field marked with * is required.</p>
          <q-form @submit.prevent="handleSubmit" class="q-gutter-y-md" @validation-error="errorMessage = 'Your description and priority have been kept.'">
            <div>
              <div class="text-weight-medium text-dark q-mb-xs">Subject *</div>
              <q-input
                  outlined
                  dense
                  v-model="form.subject"
                  placeholder="Enter a brief summary of your issue"
                  :rules="[required('Subject')]"
                  lazy-rules
                />
            </div>
            <div class="q-mb-md">
              <div class="text-weight-medium text-dark q-mb-xs">Description *</div>
              <q-input
                  outlined
                  dense
                  type="textarea"
                  rows="4"
                  v-model="form.description"
                  placeholder="Include what happened, when it started and what you have tried."
                  lazy-rules
                  :rules="[required('Description')]"
                />
            </div>
            <div class="row q-col-gutter-md">
              <div class="col-12 col-md-6">
                <div class="text-weight-medium text-dark q-mb-xs">Category *</div>
                <q-select
                    outlined
                    dense
                    v-model="form.category_id"
                    :options="categoryOptions"
                    option-label="name"
                    option-value="id"
                    emit-value
                    map-options
                    label="Select a category"
                    lazy-rules
                    :rules="[required('Category')]"
                    :loading="isLoadingCategories"
                  />
              </div>
              <div class="col-12 col-md-6">
                <div class="text-weight-medium text-dark q-mb-xs">Priority *</div>
                <q-select
                    outlined
                    dense
                    v-model="form.priority"
                    :options="priorityOptions"
                    option-label="label"
                    option-value="value"
                    emit-value
                    map-options
                    placeholder="Select a priority"
                    lazy-rules
                    :rules="[required('Priority')]"
                  />
              </div>
              <div class="col-12">
                <div class="text-subtitle1 text-secondary">
                  Urgent: work is blocked for multiple people. High: a critical task is affected. Medium: normal support. Low: a non-blocking request.
                </div>
              </div>
            </div>
            <div class="row justify-end q-mt-lg">
              <div class="col-12 row q-col-gutter-md justify-end">
                <q-btn
                  flat
                  no-caps
                  color="grey-7"
                  label="Cancel"
                  class="q-py-sm text-weight-medium q-mr-sm"
                  style="border-radius: 8px; height: 44px;"
                  :to="{ name: 'tickets' }"
                  :disable="isLoading"
                />
                <q-btn
                  type="submit"
                  color="primary"
                  label="Submit Ticket"
                  no-caps
                  class="q-py-sm text-weight-medium"
                  style="border-radius: 8px; height: 44px;"
                  :loading="isLoading"
                  :disable="isLoading"
                />
              </div>
            </div>
          </q-form>
        </q-card>
       </div>
      <!-- Right column -->
      <div class="col-12 col-md-4 q-gutter-y-md">
        <q-card flat bordered class="bg-white q-pa-lg q-card">
          <h4 class="text-h4 text-weight-bold q-mb-sm q-mt-sm">What Happens next?</h4>
          <p class="text-subtitle1 text-secondary">
            Your request is created as OPEN. The support team reviews the category and priority, then assigns an agent.
          </p>
          <p class="text-subtitle1 text-secondary">
            Track progress and add comments from My Tickets.
          </p>
        </q-card>
        <q-card flat bordered class="bg-white q-pa-lg q-card">
          <h4 class="text-h4 text-weight-bold q-mb-sm q-mt-sm">Before you submit</h4>
          <p class="text-subtitle1 text-secondary">
           Include any error messages and the steps to reproduce the issue. Never share passwords or confidential client data in a ticket.
          </p>
        </q-card>
      </div>
    </div>
  </q-page>
</template>
<script setup>
import { onMounted, reactive, ref } from 'vue';
import { api } from 'boot/axios';
import { required } from 'src/utils/validation';
import { useRouter } from 'vue-router';
import { useQuasar } from 'quasar';
import AlertBanner from 'src/components/AlertBanner.vue';
const form = reactive({
  subject: '',
  description: '',
  priority: 'medium',
  category_id: null,
});

const $q = useQuasar();
const router = useRouter();

const categoryOptions = ref([]);
const errorMessage = ref('');
const isLoading = ref(false);
const isLoadingCategories = ref(false);

const priorityOptions = [
  { label: 'LOW', value: 'low' },
  { label: 'MEDIUM', value: 'medium' },
  { label: 'HIGH', value: 'high' },
  { label: 'URGENT', value: 'urgent' },
];

const fetchCategories = async () => {
  isLoadingCategories.value = true;
  try {
    const response = await api.get('/ticket-categories?active_only=true');
    categoryOptions.value = response.data.data || [];
  } catch (error) {
    console.error('Error fetching categories:', error);
    $q.notify({
      type: 'negative',
      message: 'Failed to load categories. Please try again later.',
    });
  } finally {
    isLoadingCategories.value = false;
  }
}

const handleSubmit = async () => {
  errorMessage.value = ''; // Reset error message
  isLoading.value = true;

  try {
    const response = await api.post('/tickets', form);
    $q.notify({
      type: 'positive',
      message: 'Ticket created successfully!',
    });
    router.push('/tickets/' + response.data.data.id);
  } catch (error) {
    console.error('Error creating ticket:', error);
    if (error.response && error.response.data && error.response.data.message) {
      errorMessage.value = error.response.data.message;
    } else {
      errorMessage.value = 'An unexpected error occurred. Please try again.';
    }
  } finally {
    isLoading.value = false;
  }
}

onMounted(() => {
  fetchCategories();
});
</script>
