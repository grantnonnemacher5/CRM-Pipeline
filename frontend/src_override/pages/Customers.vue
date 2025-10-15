<template>
  <div class="min-h-screen bg-gray-50 py-6 px-4">
    <div class="max-w-7xl mx-auto">
      <!-- Header -->
      <div class="flex justify-between items-center mb-8">
        <div>
          <h1 class="text-2xl font-bold text-gray-800">Clients</h1>
          <p class="text-gray-600">Manage your clients database</p>
        </div>
        <button
          @click="showAddCustomer = true"
          class="px-4 py-2 bg-gray-900 hover:bg-gray-800 text-white rounded-md font-medium transition-colors duration-200 flex items-center"
        >
          <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
          </svg>
          Add Client
        </button>
      </div>

      <!-- Search and Filter Bar -->
      <div class="bg-white rounded-lg p-4 mb-6 border border-gray-200 shadow-sm">
        <div class="flex flex-col md:flex-row gap-4">
          <!-- Search -->
          <div class="flex-1">
            <div class="relative">
              <input
                v-model="searchQuery"
                type="text"
                placeholder="Search clients by name, email, or phone..."
                class="w-full pl-10 pr-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800 placeholder-gray-500"
              >
              <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                </svg>
              </div>
            </div>
          </div>
          
          <!-- Filters -->
          <div class="flex flex-wrap gap-4">
            <select
              v-model="filters.status"
              class="px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800 text-sm"
            >
              <option value="all">All Status</option>
              <option value="active">Active</option>
              <option value="disabled">Disabled</option>
            </select>
            
            <select
              v-model="filters.type"
              class="px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800 text-sm"
            >
              <option value="all">All Types</option>
              <option value="Individual">Individual</option>
              <option value="Company">Company</option>
            </select>
          </div>
        </div>
      </div>

      <!-- Stats Cards -->
      <div class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-6">
        <div class="bg-white rounded-lg p-4 border border-gray-200 shadow-sm">
          <div class="text-sm text-gray-600">Total Clients</div>
          <div class="text-2xl font-bold text-gray-800">{{ filteredCustomers.length }}</div>
        </div>
        <div class="bg-white rounded-lg p-4 border border-gray-200 shadow-sm">
          <div class="text-sm text-gray-600">Active</div>
          <div class="text-2xl font-bold text-green-600">{{ activeCustomersCount }}</div>
        </div>
        <div class="bg-white rounded-lg p-4 border border-gray-200 shadow-sm">
          <div class="text-sm text-gray-600">Companies</div>
          <div class="text-2xl font-bold text-blue-600">{{ companyCustomersCount }}</div>
        </div>
        <div class="bg-white rounded-lg p-4 border border-gray-200 shadow-sm">
          <div class="text-sm text-gray-600">Individuals</div>
          <div class="text-2xl font-bold text-purple-600">{{ individualCustomersCount }}</div>
        </div>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="flex justify-center items-center py-12">
        <div class="animate-spin rounded-full h-12 w-12 border-b-2 bordbg-gray-900"></div>
      </div>

      <!-- Clients Table -->
      <div v-else class="bg-white rounded-lg border border-gray-200 shadow-sm overflow-hidden">
        <!-- Table Header -->
        <div class="grid grid-cols-12 gap-4 px-6 py-3 bg-gray-50 text-gray-700 text-sm font-medium border-b border-gray-200">
          <div class="col-span-3">Client</div>
          <div class="col-span-3">Contact Info</div>
          <div class="col-span-4">Address</div>
          <div class="col-span-1">Last Updated</div>
          <div class="col-span-1 text-center">Status</div>
        </div>

        <!-- Table Body -->
        <div v-if="filteredCustomers.length > 0">
          <div
            v-for="customer in filteredCustomers"
            :key="customer.name"
            @click="viewCustomer(customer)"
            class="grid grid-cols-12 gap-4 px-6 py-4 border-b border-gray-100 hover:bg-gray-50 transition-colors duration-150 cursor-pointer"
          >
            <!-- Client Info -->
            <div class="col-span-3 flex items-center space-x-3">
              <div class="w-10 h-10 bg-gray-900 rounded-full flex items-center justify-center text-white font-bold text-sm">
                {{ getInitials(customer.customer_name) }}
              </div>
              <div>
                <h3 class="text-gray-800 font-medium">
                  {{ customer.customer_name || 'Unnamed Client' }}
                </h3>
                <p class="text-gray-600 text-sm">{{ customer.customer_type || 'N/A' }}</p>
              </div>
            </div>

            <!-- Contact Info -->
            <div class="col-span-3">
              <div class="flex flex-col space-y-2">
                <div class="flex items-center text-sm text-gray-700">
                  <svg class="w-4 h-4 mr-2 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                  </svg>
                  {{ customer.email_id || 'No email' }}
                </div>
                <div class="flex items-center text-sm text-gray-700" v-if="customer.mobile_no">
                  <svg class="w-4 h-4 mr-2 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
                  </svg>
                  {{ customer.mobile_no }}
                </div>
              </div>
            </div>

            <!-- Address -->
            <div class="col-span-4">
              <div class="flex items-center">
                <svg class="w-4 h-4 mr-2 text-gray-500 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                </svg>
                <div class="text-sm text-gray-700 truncate" :title="getFullAddress(customer)">
                  {{ getDisplayAddress(customer) }}
                </div>
              </div>
            </div>


            <!-- Last Updated -->
            <div class="col-span-1 flex items-center text-sm text-gray-600">
              {{ formatRelativeTime(customer.modified) }}
            </div>

            <!-- Status -->
            <div class="col-span-1 flex justify-center items-center">
              <span
                :class="customer.disabled ? 'bg-red-100 text-red-800' : 'bg-green-100 text-green-800'"
                class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-medium"
              >
                {{ customer.disabled ? 'Disabled' : 'Active' }}
              </span>
            </div>
          </div>
        </div>

        <!-- Empty State -->
        <div v-else class="text-center py-12">
          <svg class="w-16 h-16 text-gray-300 mx-auto mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
          </svg>
          <h3 class="text-lg font-medium text-gray-800 mb-2">No clients found</h3>
          <p class="text-gray-600 mb-4">Get started by adding your first client</p>
          <button
            @click="showAddCustomer = true"
            class="px-4 py-2 bg-gray-900 hover:bg-gray-800 text-white rounded-md font-medium transition-colors"
          >
            Add Your First Client
          </button>
        </div>
      </div>

      <!-- Add Customer Modal -->
      <div
        v-if="showAddCustomer"
        class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4"
        @click="cancelEdit"
      >
        <div
          class="bg-white rounded-lg shadow-xl w-full max-w-2xl max-h-[90vh] overflow-y-auto border border-gray-200"
          @click.stop
        >
          <div class="p-6 border-b border-gray-200 bg-gray-50">
            <h3 class="text-xl font-semibold text-gray-800">
              Add New Customer
            </h3>
          </div>

          <form @submit.prevent="saveCustomer" class="p-6 space-y-6">
            <!-- Primary Contact Details -->
            <div>
              <h4 class="text-lg font-medium text-gray-800 mb-4">Primary Contact Details</h4>
              <p class="text-sm text-gray-600 mb-4">Provide the main point of contact to ensure smooth communication and reliable client records.</p>
              <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Title</label>
                  <select
                    v-model="customerForm.salutation"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                    <option value="">No title</option>
                    <option value="Mr">Mr</option>
                    <option value="Mrs">Mrs</option>
                    <option value="Ms">Ms</option>
                    <option value="Dr">Dr</option>
                  </select>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">First Name</label>
                  <input
                    v-model="customerForm.first_name"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Last Name</label>
                  <input
                    v-model="customerForm.last_name"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
              </div>
              <div class="mt-4">
                <label class="block text-sm font-medium text-gray-700 mb-2">Company Name</label>
                <input
                  v-model="customerForm.company_name"
                  type="text"
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                >
              </div>
            </div>

            <!-- Communication -->
            <div class="mt-6">
              <h4 class="text-lg font-medium text-gray-800 mb-4">Communication</h4>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Phone Number</label>
                  <input
                    v-model="customerForm.mobile_no"
                    type="tel"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Email</label>
                  <input
                    v-model="customerForm.email_id"
                    type="email"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
              </div>
            </div>

            <!-- Customer Type -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Customer Type</label>
              <select
                v-model="customerForm.customer_type"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
              >
                <option value="Individual">Individual</option>
                <option value="Company">Company</option>
              </select>
            </div>

            <!-- Property Address -->
            <div class="mt-6">
              <h4 class="text-lg font-medium text-gray-800 mb-4">Property Address</h4>
              <p class="text-sm text-gray-600 mb-4">Enter the primary service address, billing address, or any additional locations where services may take place.</p>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Street 1</label>
                  <input
                    v-model="customerForm.address_line1"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Street 2</label>
                  <input
                    v-model="customerForm.address_line2"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">City</label>
                  <input
                    v-model="customerForm.city"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">State/Province</label>
                  <input
                    v-model="customerForm.state"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Country</label>
                  <select
                    v-model="customerForm.country"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                    <option value="United States">United States</option>
                    <option value="United Kingdom">United Kingdom</option>
                    <!-- Add more countries as needed -->
                  </select>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Postal Code</label>
                  <input
                    v-model="customerForm.pincode"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ribg-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
              </div>
            </div>

            <div class="flex justify-end space-x-3 pt-6 border-t border-gray-200">
              <button
                type="button"
                @click="cancelEdit"
                class="px-6 py-2 border border-gray-300 text-gray-700 bg-white hover:bg-gray-50 rounded-md font-medium transition-colors duration-200"
              >
                Cancel
              </button>
              <button
                type="submit"
                :disabled="isSaving"
                :class="[
                  'px-6 py-2 rounded-md font-medium transition-colors duration-200 flex items-center',
                  isSaving
                    ? 'bg-gray-400 cursor-not-allowed text-white'
                    : 'bg-gray-900 hover:bg-gray-800 text-white'
                ]"
              >
                <svg v-if="isSaving" class="animate-spin -ml-1 mr-2 h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                </svg>
                {{ isSaving ? 'Saving...' : 'Save Customer' }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const customers = ref([])
const loading = ref(false)
const showAddCustomer = ref(false)
const isSaving = ref(false)
const searchQuery = ref('')

const filters = ref({
  status: 'all',
  type: 'all'
})

const customerForm = ref({
  salutation: '',
  first_name: '',
  last_name: '',
  company_name: '',
  mobile_no: '',
  email_id: '',
  customer_type: 'Individual',
  address_line1: '',
  address_line2: '',
  city: '',
  state: '',
  country: '',
  pincode: '',
  territory: '',
  disabled: 0
})




// Computed properties
const filteredCustomers = computed(() => {
  return customers.value.filter(customer => {
    // Search filter
    if (searchQuery.value) {
      const query = searchQuery.value.toLowerCase()
      const matchesSearch = 
        (customer.customer_name && customer.customer_name.toLowerCase().includes(query)) ||
        (customer.email_id && customer.email_id.toLowerCase().includes(query)) ||
        (customer.mobile_no && customer.mobile_no.includes(query)) ||
        (customer.address_html && customer.address_html.toLowerCase().includes(query))
      if (!matchesSearch) return false
    }

    // Status filter
    if (filters.value.status !== 'all') {
      if (filters.value.status === 'active' && customer.disabled) return false
      if (filters.value.status === 'disabled' && !customer.disabled) return false
    }

    // Type filter
    if (filters.value.type !== 'all' && customer.customer_type !== filters.value.type) {
      return false
    }

    return true
  })
})

const activeCustomersCount = computed(() => {
  return customers.value.filter(c => !c.disabled).length
})

const companyCustomersCount = computed(() => {
  return customers.value.filter(c => c.customer_type === 'Company').length
})

const individualCustomersCount = computed(() => {
  return customers.value.filter(c => c.customer_type === 'Individual').length
})

// Fetch customers
// Fetch customers with address data
const fetchCustomers = async () => {
  loading.value = true
  try {
    const response = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Customer',
        fields: [
          'name', 
          'customer_name', 
          'customer_type', 
          'email_id', 
          'mobile_no', 
          'disabled', 
          'modified', 
          'address_html',
          'customer_primary_address'
        ],
        limit: 200,
        order_by: 'modified desc'
      })
    })

    if (response.ok) {
      const data = await response.json()
      const customersData = data.message || []
      
      // Fetch address data for customers who have primary addresses
      const customersWithAddresses = await Promise.all(
        customersData.map(async (customer) => {
          if (customer.customer_primary_address) {
            try {
              const addressResponse = await fetch('/api/method/frappe.client.get', {
                method: 'POST',
                headers: {
                  'Content-Type': 'application/json',
                  'X-Frappe-CSRF-Token': await getCSRFToken()
                },
                body: JSON.stringify({
                  doctype: 'Address',
                  name: customer.customer_primary_address
                })
              })

              if (addressResponse.ok) {
                const addressData = await addressResponse.json()
                customer.address_data = addressData.message
              }
            } catch (error) {
              console.error('Error fetching address for customer:', customer.name, error)
            }
          }
          return customer
        })
      )
      
      customers.value = customersWithAddresses
    } else {
      console.error('Failed to fetch customers')
    }
  } catch (error) {
    console.error('Error fetching customers:', error)
  } finally {
    loading.value = false
  }
}

// Get CSRF Token
const getCSRFToken = async () => {
  try {
    const response = await fetch('/api/method/frappe.csrf_token.get_csrf_token')
    const data = await response.json()
    return data.message.csrf_token
  } catch (error) {
    console.error('Error getting CSRF token:', error)
    return ''
  }
}

// Save customer
// Save customer
const saveCustomer = async () => {
  isSaving.value = true
  try {
    // Determine customer name
    let customerName = ''
    if (customerForm.value.customer_type === 'Company' && customerForm.value.company_name) {
      customerName = customerForm.value.company_name
    } else {
      customerName = `${customerForm.value.first_name} ${customerForm.value.last_name}`.trim()
    }

    if (!customerName) {
      alert('Please provide either company name or first and last name')
      return
    }

    // Prepare customer data
    const customerData = {
      doctype: 'Customer',
      customer_name: customerName,
      customer_type: customerForm.value.customer_type,
      salutation: customerForm.value.salutation,
      email_id: customerForm.value.email_id,
      mobile_no: customerForm.value.mobile_no,
      territory: customerForm.value.territory,
      disabled: customerForm.value.disabled
    }

    // Create customer
    const customerResponse = await fetch('/api/method/frappe.client.insert', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doc: customerData
      })
    })

    if (!customerResponse.ok) {
      const errorData = await customerResponse.json()
      throw new Error(errorData.message || 'Failed to save customer')
    }

    const customerResult = await customerResponse.json()
    const customerNameId = customerResult.message.name

    let addressName = null

    // Create address if address data is provided
    if (customerForm.value.address_line1 || customerForm.value.city) {
      const addressData = {
        doctype: 'Address',
        address_title: customerName,
        address_type: 'Billing',
        address_line1: customerForm.value.address_line1,
        address_line2: customerForm.value.address_line2,
        city: customerForm.value.city,
        state: customerForm.value.state,
        country: customerForm.value.country,
        pincode: customerForm.value.pincode,
        is_primary_address: 1,
        links: [{
          link_doctype: 'Customer',
          link_name: customerNameId
        }]
      }

      const addressResponse = await fetch('/api/method/frappe.client.insert', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': await getCSRFToken()
        },
        body: JSON.stringify({
          doc: addressData
        })
      })

      if (!addressResponse.ok) {
        const errorData = await addressResponse.json()
        throw new Error(errorData.message || 'Failed to save address')
      }

      const addressResult = await addressResponse.json()
      addressName = addressResult.message.name

      // 🔥 CRITICAL: Link the address back to customer's primary address field
      await fetch('/api/method/frappe.client.set_value', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': await getCSRFToken()
        },
        body: JSON.stringify({
          doctype: 'Customer',
          name: customerNameId,
          fieldname: 'customer_primary_address',
          value: addressName
        })
      })
    }

    await fetchCustomers()
    cancelEdit()
    showAlert('Customer created successfully!', 'green')
  } catch (error) {
    console.error('Error saving customer:', error)
    showAlert('Error saving customer: ' + error.message, 'red')
  } finally {
    isSaving.value = false
  }
}

// View customer details
const viewCustomer = (customer) => {
  router.push(`/customers/${customer.name}`)
}

// Cancel editing
const cancelEdit = () => {
  showAddCustomer.value = false
  customerForm.value = {
    salutation: '',
    first_name: '',
    last_name: '',
    company_name: '',
    mobile_no: '',
    email_id: '',
    customer_type: 'Individual',
    address_line1: '',
    address_line2: '',
    city: '',
    state: '',
    country: '',
    pincode: '',
    territory: '',
    disabled: 0
  }
}

const showAlert = (message, type) => {
  const alertDiv = document.createElement('div')
  alertDiv.className = `fixed top-4 right-4 px-6 py-3 rounded-lg shadow-lg z-50 ${
    type === 'green' ? 'bg-green-500 text-white' : 'bg-red-500 text-white'
  }`
  alertDiv.textContent = message
  document.body.appendChild(alertDiv)
  setTimeout(() => document.body.removeChild(alertDiv), 3000)
}


// Helper functions
const getInitials = (name) => {
  if (!name) return '?'
  return name.split(' ').map(word => word[0]).join('').toUpperCase().slice(0, 2)
}

const formatAddress = (addressHtml) => {
  if (!addressHtml) return ''
  
  // Remove HTML tags and convert line breaks to commas
  const plainText = addressHtml
    .replace(/<br\s*\/?>/gi, ', ')
    .replace(/<[^>]*>/g, '')
    .replace(/,+/g, ',')
    .replace(/,\s*,/g, ',')
    .replace(/^\s*,\s*|\s*,\s*$/g, '')
    .trim()
  
  return plainText
}


const formatRelativeTime = (dateString) => {
  if (!dateString) return ''
  const date = new Date(dateString)
  const now = new Date()
  const diffMs = now - date
  const diffDays = Math.floor(diffMs / (1000 * 60 * 60 * 24))
  
  if (diffDays === 0) return 'today'
  if (diffDays === 1) return 'yesterday'
  if (diffDays < 7) return `${diffDays}d ago`
  if (diffDays < 30) return `${Math.floor(diffDays / 7)}w ago`
  return `${Math.floor(diffDays / 30)}mo ago`
}


// Get display address for table
const getDisplayAddress = (customer) => {
  // First try to use the address data from the Address doctype
  if (customer.address_data) {
    const addr = customer.address_data
    const addressParts = [
      addr.address_line1,
      addr.address_line2,
      addr.city,
      addr.state,
      addr.country,
      addr.pincode
    ].filter(part => part && part.trim())
    
    if (addressParts.length > 0) {
      return addressParts.join(', ')
    }
  }
  
  // Fallback to formatted primary_address field
  if (customer.primary_address) {
    return formatDisplayAddress(customer.primary_address)
  }
  
  // Final fallback
  return 'No address'
}

// Get full address for tooltip
const getFullAddress = (customer) => {
  // Use address data from Address doctype if available
  if (customer.address_data) {
    const addr = customer.address_data
    const addressParts = [
      addr.address_line1,
      addr.address_line2,
      addr.city,
      addr.state,
      addr.country,
      addr.pincode
    ].filter(part => part && part.trim())
    
    if (addressParts.length > 0) {
      return addressParts.join(', ')
    }
  }
  
  // Fallback to formatted primary_address
  if (customer.primary_address) {
    return formatDisplayAddress(customer.primary_address)
  }
  
  return 'No address available'
}

const formatDisplayAddress = (addressHtml) => {
  if (!addressHtml) return ''
  
  // Remove HTML tags and convert line breaks to commas
  const plainText = addressHtml
    .replace(/<br\s*\/?>/gi, ', ') // Convert <br> to commas
    .replace(/<[^>]*>/g, '') // Remove any remaining HTML tags
    .replace(/\s+/g, ' ') // Replace multiple spaces with single space
    .replace(/,+/g, ',') // Remove duplicate commas
    .replace(/,\s*,/g, ',') // Remove commas with spaces between
    .replace(/^\s*,\s*|\s*,\s*$/g, '') // Remove leading/trailing commas
    .trim()
  
  return plainText
}




onMounted(() => {
  fetchCustomers()
})
</script>