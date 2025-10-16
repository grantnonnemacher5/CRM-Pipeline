<template>
  <div class="min-h-screen bg-gray-50 py-6 px-4">
    <div class="max-w-6xl mx-auto">
      <!-- Notification Toast -->
      <div 
        v-if="notification.show"
        class="fixed top-4 right-4 z-50 transition-all duration-300 transform"
        :class="notification.show ? 'translate-x-0 opacity-100' : 'translate-x-full opacity-0'"
      >
        <div 
          class="rounded-lg shadow-lg p-4 flex items-center space-x-3 max-w-sm"
          :class="{
            'bg-green-50 border border-green-200': notification.type === 'success',
            'bg-red-50 border border-red-200': notification.type === 'error',
            'bg-blue-50 border border-blue-200': notification.type === 'info'
          }"
        >
          <div 
            class="flex-shrink-0"
            :class="{
              'text-green-400': notification.type === 'success',
              'text-red-400': notification.type === 'error',
              'text-blue-400': notification.type === 'info'
            }"
          >
            <svg v-if="notification.type === 'success'" class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
            </svg>
            <svg v-else-if="notification.type === 'error'" class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd" />
            </svg>
            <svg v-else class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd" />
            </svg>
          </div>
          <div class="flex-1">
            <p 
              class="text-sm font-medium"
              :class="{
                'text-green-800': notification.type === 'success',
                'text-red-800': notification.type === 'error',
                'text-blue-800': notification.type === 'info'
              }"
            >
              {{ notification.message }}
            </p>
          </div>
          <button 
            @click="notification.show = false"
            class="flex-shrink-0 ml-4"
            :class="{
              'text-green-400 hover:text-green-600': notification.type === 'success',
              'text-red-400 hover:text-red-600': notification.type === 'error',
              'text-blue-400 hover:text-blue-600': notification.type === 'info'
            }"
          >
            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Confirmation Modal -->
      <div 
        v-if="confirmationModal.show"
        class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4"
      >
        <div class="bg-white rounded-lg shadow-xl max-w-md w-full p-6">
          <div class="flex items-center space-x-3 mb-4">
            <div 
              class="flex-shrink-0 w-8 h-8 rounded-full flex items-center justify-center"
              :class="{
                'bg-red-100': confirmationModal.type === 'delete',
                'bg-blue-100': confirmationModal.type === 'status'
              }"
            >
              <svg 
                v-if="confirmationModal.type === 'delete'" 
                class="w-5 h-5 text-red-600" 
                fill="none" 
                stroke="currentColor" 
                viewBox="0 0 24 24"
              >
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.964-.833-2.732 0L4.082 16.5c-.77.833.192 2.5 1.732 2.5z" />
              </svg>
              <svg 
                v-else 
                class="w-5 h-5 text-blue-600" 
                fill="none" 
                stroke="currentColor" 
                viewBox="0 0 24 24"
              >
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.964-.833-2.732 0L4.082 16.5c-.77.833.192 2.5 1.732 2.5z" />
              </svg>
            </div>
            <h3 class="text-lg font-semibold text-gray-900">
              {{ confirmationModal.title }}
            </h3>
          </div>
          <p class="text-gray-600 mb-6">
            {{ confirmationModal.message }}
          </p>
          <div class="flex justify-end space-x-3">
            <button
              @click="confirmationModal.show = false"
              class="px-4 py-2 text-gray-700 bg-white border border-gray-300 rounded-md hover:bg-gray-50 transition-colors duration-200 font-medium"
            >
              Cancel
            </button>
            <button
              @click="confirmAction"
              :class="{
                'bg-red-600 hover:bg-red-700': confirmationModal.type === 'delete',
                'bg-blue-600 hover:blue-700': confirmationModal.type === 'status'
              }"
              class="px-4 py-2 text-white rounded-md transition-colors duration-200 font-medium"
            >
              {{ confirmationModal.confirmText }}
            </button>
          </div>
        </div>
      </div>

      <!-- Edit Customer Modal -->
      <div
        v-if="showEditCustomer"
        class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4"
        @click="cancelEdit"
      >
        <div
          class="bg-white rounded-lg shadow-xl w-full max-w-2xl max-h-[90vh] overflow-y-auto border border-gray-200"
          @click.stop
        >
          <div class="p-6 border-b border-gray-200 bg-gray-50">
            <h3 class="text-xl font-semibold text-gray-800">
              {{ isEditing ? 'Edit Customer' : 'Add New Customer' }}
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
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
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
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Last Name</label>
                  <input
                    v-model="customerForm.last_name"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
              </div>
              <div class="mt-4">
                <label class="block text-sm font-medium text-gray-700 mb-2">Company Name</label>
                <input
                  v-model="customerForm.company_name"
                  type="text"
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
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
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Email</label>
                  <input
                    v-model="customerForm.email_id"
                    type="email"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
              </div>
            </div>

            <!-- Customer Type -->
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Customer Type</label>
              <select
                v-model="customerForm.customer_type"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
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
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Street 2</label>
                  <input
                    v-model="customerForm.address_line2"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">City</label>
                  <input
                    v-model="customerForm.city"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">State/Province</label>
                  <input
                    v-model="customerForm.state"
                    type="text"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
                  >
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Country</label>
                  <select
                    v-model="customerForm.country"
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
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
                    class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-gray-900 focus:border-transparent bg-white text-gray-800"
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
                {{ isSaving ? 'Saving...' : (isEditing ? 'Update Customer' : 'Save Customer') }}
              </button>
            </div>
          </form>
        </div>
      </div>

      <!-- Header -->
      <div class="flex justify-between items-center mb-8">
        <div>
          <div class="flex items-center space-x-3">
            <h1 class="text-2xl font-bold text-gray-800">{{ customer.customer_name }}</h1>
            <span 
              class="px-3 py-1 rounded-full text-sm font-medium"
              :class="customer.disabled ? 'bg-red-100 text-red-800' : 'bg-green-100 text-green-800'"
            >
              {{ customer.disabled ? 'Disabled' : 'Active' }}
            </span>
          </div>
          <p class="text-gray-600">Client Details</p>
        </div>
        <div class="flex space-x-3">
          <!-- Status and Delete Buttons -->
          <div class="flex space-x-2">
            <button
              @click="showConfirmationModal('status')"
              class="px-4 py-2 border rounded-md font-medium transition-colors duration-200 flex items-center space-x-2"
              :class="customer.disabled 
                ? 'border-green-300 text-green-700 bg-green-50 hover:bg-green-100' 
                : 'border-orange-300 text-orange-700 bg-orange-50 hover:bg-orange-100'"
            >
              <svg v-if="customer.disabled" class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
              <svg v-else class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
              </svg>
              <span>{{ customer.disabled ? 'Enable' : 'Disable' }}</span>
            </button>
            
            <button
              @click="showConfirmationModal('delete')"
              class="px-4 py-2 border border-red-300 text-red-700 bg-red-50 hover:bg-red-100 rounded-md font-medium transition-colors duration-200 flex items-center space-x-2"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
              </svg>
              <span>Delete</span>
            </button>
          </div>

          <!-- More Actions Dropdown -->
          <div class="relative">
            <button
              @click="showMoreActions = !showMoreActions"
              class="px-4 py-2 border border-gray-300 text-gray-700 bg-white hover:bg-gray-50 rounded-md font-medium transition-colors duration-200 flex items-center space-x-2"
            >
              <span>More Actions</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
              </svg>
            </button>
            
            <!-- Dropdown Menu -->
            <div 
              v-if="showMoreActions"
              class="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg border border-gray-200 z-10"
            >
              <div class="py-1">
                <!-- Create New Submenu -->
                <div class="relative group">
                  <button
                    @click="showCreateSubmenu = !showCreateSubmenu"
                    class="flex justify-between items-center w-full px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                  >
                    <span>Create New</span>
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                    </svg>
                  </button>
                  
                  <!-- Create Submenu -->
                  <div 
                    v-if="showCreateSubmenu"
                    class="absolute left-full top-0 ml-1 w-48 bg-white rounded-md shadow-lg border border-gray-200"
                  >
                    <div class="py-1">
                      <button
                        @click="createNew('Request')"
                        class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                      >
                        Request
                      </button>
                      <button
                      @click="createNew('Quote')"
                        class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                      >
                        Quote
                      </button>
                      <button
                        @click="createNew('Job')"
                        class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                      >
                        Job
                      </button>
                      <button
                        @click="createNew('Invoice')"
                        class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                      >
                        Invoice
                      </button>
                      <button
                        @click="createNew('Collect Payment')"
                        class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                      >
                        Collect Payment
                      </button>
                      <button
                        @click="createNew('Task')"
                        class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                      >
                        Task
                      </button>
                      <button
                        @click="createNew('Calendar Event')"
                        class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                      >
                        Calendar Event
                      </button>
                    </div>
                  </div>
                </div>
                
                <!-- Edit Customer -->
                <button
                  @click="editCustomer"
                  class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 transition-colors duration-200"
                >
                  Edit Customer
                </button>
              </div>
            </div>
          </div>

          <button
            @click="$router.back()"
            class="px-4 py-2 border border-gray-900 text-gray-900 bg-white hover:bg-gray-50 rounded-md font-medium transition-colors duration-200"
          >
            Back to Clients
          </button>
        </div>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="flex justify-center items-center py-12">
        <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-gray-900"></div>
      </div>

      <!-- Customer Details -->
      <div v-else class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Left Column -->
        <div class="lg:col-span-2 space-y-6">
          <!-- Properties Card -->
          <div class="bg-white rounded-lg shadow border border-gray-200 overflow-hidden">
            <div class="p-4 border-b border-gray-200 bg-gray-50 flex justify-between items-center">
              <h3 class="text-lg font-semibold text-gray-800">Properties</h3>
              <button
                @click="editProperties"
                class="text-gray-500 hover:text-gray-900 transition-colors duration-200"
              >
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                </svg>
              </button>
            </div>
            <div class="p-4">
              <div class="space-y-3">
                <div>
                  <h4 class="text-sm font-medium text-gray-700 mb-2">Primary Address</h4>
                  <p class="text-gray-600">{{ getDisplayAddress(customer) }}</p>
                </div>
                <div v-if="customer.address_data" class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm">
                  <div>
                    <span class="text-gray-500">Street:</span>
                    <p class="text-gray-800 font-medium">{{ customer.address_data.address_line1 || 'N/A' }}</p>
                    <p class="text-gray-800" v-if="customer.address_data.address_line2">{{ customer.address_data.address_line2 }}</p>
                  </div>
                  <div>
                    <span class="text-gray-500">City:</span>
                    <p class="text-gray-800 font-medium">{{ customer.address_data.city || 'N/A' }}</p>
                  </div>
                  <div>
                    <span class="text-gray-500">State/Province:</span>
                    <p class="text-gray-800 font-medium">{{ customer.address_data.state || 'N/A' }}</p>
                  </div>
                  <div>
                    <span class="text-gray-500">Postal Code:</span>
                    <p class="text-gray-800 font-medium">{{ customer.address_data.pincode || 'N/A' }}</p>
                  </div>
                  <div class="md:col-span-2">
                    <span class="text-gray-500">Country:</span>
                    <p class="text-gray-800 font-medium">{{ customer.address_data.country || 'N/A' }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Contacts Card -->
          <div class="bg-white rounded-lg shadow border border-gray-200 overflow-hidden">
            <div class="p-4 border-b border-gray-200 bg-gray-50 flex justify-between items-center">
              <h3 class="text-lg font-semibold text-gray-800">Contacts</h3>
              <button
                @click="editContacts"
                class="text-gray-500 hover:text-gray-900 transition-colors duration-200"
              >
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                </svg>
              </button>
            </div>
            <div class="p-4">
              <div class="space-y-4">
                <div>
                  <p class="text-gray-600">Name: <span class="text-gray-800 font-medium">{{ customer.customer_name }}</span></p>
                  <p class="text-gray-600">Role: <span class="text-gray-800 font-medium">{{ customer.customer_type }}</span></p>
                  <p class="text-gray-600">Phone: <span class="text-gray-800 font-medium">{{ customer.mobile_no || 'N/A' }}</span></p>
                  <p class="text-gray-600">Email: <span class="text-gray-800 font-medium">{{ customer.email_id || 'N/A' }}</span></p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Column -->
        <div class="space-y-6">
          <!-- Schedule Card -->
          <div class="bg-white rounded-lg shadow border border-gray-200 overflow-hidden">
            <div class="p-4 border-b border-gray-200 bg-gray-50">
              <div class="flex justify-between items-center">
                <h3 class="text-lg font-semibold text-gray-800">Schedule</h3>
                <span class="bg-gray-900 text-white px-2 py-1 rounded text-sm">
                  {{ filteredAppointments.length }} appointments
                </span>
              </div>
            </div>
            <div class="p-4">
              <div v-if="filteredAppointments.length === 0" class="text-center py-4">
                <p class="text-gray-500">No appointments scheduled</p>
              </div>
              <div v-else class="space-y-4">
                <div 
                  v-for="appointment in filteredAppointments" 
                  :key="appointment.name"
                  class="border border-gray-200 rounded-lg p-4 hover:border-gray-900 transition-colors duration-200 group relative"
                >

                  <div class="flex justify-between items-start mb-2">
                    <h4 class="text-gray-800 font-medium">Appointment with {{ appointment.appointment_with }}</h4>
                    <span 
                      class="px-2 py-1 rounded text-xs"
                      :class="getAppointmentStatusClass(appointment.status)"
                    >
                      {{ appointment.status }}
                    </span>
                  </div>
                  <p class="text-gray-600 text-sm mb-3">{{ appointment.customer_details }}</p>
                  
                  <div class="space-y-2 text-sm">
                    <div class="flex justify-between">
                      <span class="text-gray-600">Scheduled Time:</span>
                      <span class="text-gray-800 font-medium">{{ formatDateTime(appointment.scheduled_time) }}</span>
                    </div>
                    <div class="flex justify-between">
                      <span class="text-gray-600">End Time:</span>
                      <span class="text-gray-800 font-medium">{{ formatDateTime(appointment.custom_scheduled_end_time) }}</span>
                    </div>
                  </div>
                  
                  <div class="mt-3 pt-3 border-t border-gray-200">
                    <div class="flex justify-between items-center text-sm">
                      <span class="text-gray-600">Phone: {{ appointment.customer_phone_number }}</span>
                      <span class="text-gray-600">Email: {{ appointment.customer_email }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Billing History Card -->
          <div class="bg-white rounded-lg shadow border border-gray-200 overflow-hidden">
            <div class="p-4 border-b border-gray-200 bg-gray-50">
              <div class="flex justify-between items-center">
                <h3 class="text-lg font-semibold text-gray-800">Billing History</h3>
                <span class="bg-gray-900 text-white px-2 py-1 rounded text-sm">
                  {{ salesInvoices.length }} invoices
                </span>
              </div>
            </div>
            <div class="p-4">
              <div v-if="salesInvoices.length === 0" class="text-center py-4">
                <p class="text-gray-500">No billing history</p>
                <p class="text-gray-500 text-sm">This client hasn't been billed yet</p>
              </div>
              <div v-else class="space-y-4">
                <div 
                  v-for="invoice in salesInvoices" 
                  :key="invoice.name"
                  class="border border-gray-200 rounded-lg p-4 hover:border-gray-900 transition-colors duration-200 group relative"
                >

                  <div class="flex justify-between items-start mb-3">
                    <div>
                      <h4 class="text-gray-800 font-medium">{{ invoice.name }}</h4>
                      <p class="text-gray-500 text-sm">{{ formatDate(invoice.posting_date) }}</p>
                    </div>
                    <span 
                      class="px-2 py-1 rounded text-xs"
                      :class="getInvoiceStatusClass(invoice.status)"
                    >
                      {{ invoice.status }}
                    </span>
                  </div>
                  
                  <div class="grid grid-cols-2 gap-4 text-sm mb-3">
                    <div>
                      <p class="text-gray-500">Due Date</p>
                      <p class="text-gray-800 font-medium">{{ formatDate(invoice.due_date) }}</p>
                    </div>
                    <div>
                      <p class="text-gray-500">Grand Total</p>
                      <p class="text-gray-800 font-medium">{{ formatCurrency(invoice.grand_total, invoice.currency) }}</p>
                    </div>
                  </div>
                  
                  <div class="flex justify-between items-center text-sm pt-3 border-t border-gray-200">
                    <span class="text-gray-500">
                      Outstanding: {{ formatCurrency(invoice.outstanding_amount, invoice.currency) }}
                    </span>
                    <button 
                      @click="viewInvoice(invoice.name)"
                      class="text-gray-900 hover:text-green-600 transition-colors duration-200"
                    >
                      View Details
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Current Balance Card -->
          <div class="bg-white rounded-lg shadow border border-gray-200 overflow-hidden">
            <div class="p-4 border-b border-gray-200 bg-gray-50">
              <h3 class="text-lg font-semibold text-gray-800">Current Balance</h3>
            </div>
            <div class="p-4">
              <p class="text-2xl font-bold text-gray-800 mb-2">
                {{ formatCurrency(totalOutstanding, defaultCurrency) }}
              </p>
              <p class="text-gray-600 text-sm">Total Outstanding Amount</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Tabbed Interface for Jobs/Timesheets/Appointments/Expenses -->
      <div class="mt-6 bg-white rounded-lg shadow border border-gray-200 overflow-hidden">
        <div class="border-b border-gray-200">
          <nav class="flex">
            <button
              @click="activeTab = 'jobs'"
              :class="['px-4 py-3 text-sm font-medium transition-colors duration-200', 
                      activeTab === 'jobs' 
                        ? 'text-gray-900 border-b-2 border-gray-900 bg-gray-50' 
                        : 'text-gray-500 hover:text-gray-700']"
            >
              Jobs ({{ filteredTasks.length }})
            </button>
            <button
              @click="activeTab = 'timesheets'"
              :class="['px-4 py-3 text-sm font-medium transition-colors duration-200', 
                      activeTab === 'timesheets' 
                        ? 'text-gray-900 border-b-2 border-gray-900 bg-gray-50' 
                        : 'text-gray-500 hover:text-gray-700']"
            >
              Timesheets ({{ timesheets.length }})
            </button>
            <button
              @click="activeTab = 'appointments'"
              :class="['px-4 py-3 text-sm font-medium transition-colors duration-200', 
                      activeTab === 'appointments' 
                        ? 'text-gray-900 border-b-2 border-gray-900 bg-gray-50' 
                        : 'text-gray-500 hover:text-gray-700']"
            >
              Appointments ({{ filteredAppointments.length }})
            </button>
            <button
              @click="activeTab = 'expenses'"
              :class="['px-4 py-3 text-sm font-medium transition-colors duration-200', 
                      activeTab === 'expenses' 
                        ? 'text-gray-900 border-b-2 border-gray-900 bg-gray-50' 
                        : 'text-gray-500 hover:text-gray-700']"
            >
              Expenses ({{ expenses.length }})
            </button>
            <button
              @click="activeTab = 'quotes'"
              :class="['px-4 py-3 text-sm font-medium transition-colors duration-200', 
                      activeTab === 'quotes' 
                        ? 'text-gray-900 border-b-2 border-gray-900 bg-gray-50' 
                        : 'text-gray-500 hover:text-gray-700']"
            >
              Quotes ({{ quotes.length }})
            </button>
          </nav>
        </div>
        
        <!-- Tab Content -->
        <div class="p-4">
          <!-- Jobs Tab -->
          <div v-if="activeTab === 'jobs'">
            <div class="flex justify-between items-center mb-4">
              <h3 class="text-lg font-semibold text-gray-800">Jobs</h3>
              <button
                @click="createNew('Job')"
                class="px-4 py-2 bg-gray-900 text-white rounded-md hover:bg-green-600 transition-colors duration-200 text-sm font-medium"
              >
                Create New Job
              </button>
            </div>
            <div v-if="filteredTasks.length === 0" class="text-center py-4">
              <p class="text-gray-500">No jobs found for this customer</p>
            </div>
            <div v-else class="space-y-4">
              <div 
                v-for="task in filteredTasks" 
                :key="task.name"
                class="border border-gray-200 rounded-lg p-4 hover:border-gray-900 transition-colors duration-200 group relative"
              >

                <div class="flex justify-between items-start mb-2">
                  <h4 class="text-gray-800 font-medium">{{ task.subject }}</h4>
                  <span 
                    class="px-2 py-1 rounded text-xs"
                    :class="getStatusClass(task.status)"
                  >
                    {{ task.status }}
                  </span>
                </div>
                <p class="text-gray-600 text-sm mb-2" v-html="task.description"></p>
                <div class="grid grid-cols-2 gap-2 text-sm">
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Type:</span> {{ task.type }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Priority:</span> {{ task.priority }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Start:</span> {{ formatDate(task.exp_start_date) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">End:</span> {{ formatDate(task.exp_end_date) }}
                  </div>
                </div>
                <div class="mt-3 pt-3 border-t border-gray-200">
                  <div class="flex justify-between items-center text-sm">
                    <span class="text-gray-600">Progress: {{ task.progress }}%</span>
                    <span class="text-gray-600">Expected Time: {{ task.expected_time }}h</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Timesheets Tab -->
          <div v-else-if="activeTab === 'timesheets'">
            <div class="flex justify-between items-center mb-4">
              <h3 class="text-lg font-semibold text-gray-800">Timesheets</h3>
              <button
                @click="createNew('Timesheet')"
                class="px-4 py-2 bg-gray-900 text-white rounded-md hover:bg-green-600 transition-colors duration-200 text-sm font-medium"
              >
                Create New Timesheet
              </button>
            </div>
            <div v-if="timesheets.length === 0" class="text-center py-4">
              <p class="text-gray-500">No timesheets found for this customer</p>
            </div>
            <div v-else class="space-y-4">
              <div 
                v-for="timesheet in timesheets" 
                :key="timesheet.name"
                class="border border-gray-200 rounded-lg p-4 hover:border-gray-900 transition-colors duration-200 group relative"
              >

                <div class="flex justify-between items-start mb-2">
                  <h4 class="text-gray-800 font-medium">{{ timesheet.employee_name }}</h4>
                  <span 
                    class="px-2 py-1 rounded text-xs"
                    :class="getTimesheetStatusClass(timesheet.status)"
                  >
                    {{ timesheet.status }}
                  </span>
                </div>
                <div class="grid grid-cols-2 gap-2 text-sm">
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Start Date:</span> {{ formatDate(timesheet.start_date) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">End Date:</span> {{ formatDate(timesheet.end_date) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Total Hours:</span> {{ timesheet.total_hours }}h
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Billing Hours:</span> {{ timesheet.total_billable_hours }}h
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Appointments Tab -->
          <div v-else-if="activeTab === 'appointments'">
            <div class="flex justify-between items-center mb-4">
              <h3 class="text-lg font-semibold text-gray-800">Appointments</h3>
              <button
                @click="createNew('Appointment')"
                class="px-4 py-2 bg-gray-900 text-white rounded-md hover:bg-green-600 transition-colors duration-200 text-sm font-medium"
              >
                Create New Appointment
              </button>
            </div>
            <div v-if="filteredAppointments.length === 0" class="text-center py-4">
              <p class="text-gray-500">No appointments scheduled</p>
            </div>
            <div v-else class="space-y-4">
              <div 
                v-for="appointment in filteredAppointments" 
                :key="appointment.name"
                class="border border-gray-200 rounded-lg p-4 hover:border-gray-900 transition-colors duration-200 group relative"
              >

                <div class="flex justify-between items-start mb-2">
                  <h4 class="text-gray-800 font-medium">Appointment with {{ appointment.appointment_with }}</h4>
                  <span 
                    class="px-2 py-1 rounded text-xs"
                    :class="getAppointmentStatusClass(appointment.status)"
                    >
                    {{ appointment.status }}
                  </span>
                </div>
                <p class="text-gray-600 text-sm mb-3">{{ appointment.customer_details }}</p>
                
                <div class="space-y-2 text-sm">
                  <div class="flex justify-between">
                    <span class="text-gray-600">Scheduled Time:</span>
                    <span class="text-gray-800 font-medium">{{ formatDateTime(appointment.scheduled_time) }}</span>
                  </div>
                  <div class="flex justify-between">
                    <span class="text-gray-600">End Time:</span>
                    <span class="text-gray-800 font-medium">{{ formatDateTime(appointment.custom_scheduled_end_time) }}</span>
                  </div>
                </div>
                
                <div class="mt-3 pt-3 border-t border-gray-200">
                  <div class="flex justify-between items-center text-sm">
                    <span class="text-gray-600">Phone: {{ appointment.customer_phone_number }}</span>
                    <span class="text-gray-600">Email: {{ appointment.customer_email }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Expenses Tab -->
          <div v-else-if="activeTab === 'expenses'">
            <div class="flex justify-between items-center mb-4">
              <h3 class="text-lg font-semibold text-gray-800">Expenses</h3>
              <button
                @click="createNew('Expense')"
                class="px-4 py-2 bg-gray-900 text-white rounded-md hover:bg-green-600 transition-colors duration-200 text-sm font-medium"
              >
                Create New Expense
              </button>
            </div>
            <div v-if="expenses.length === 0" class="text-center py-4">
              <p class="text-gray-500">No expenses found for this customer</p>
            </div>
            <div v-else class="space-y-4">
              <div 
                v-for="expense in expenses" 
                :key="expense.name"
                class="border border-gray-200 rounded-lg p-4 hover:border-gray-900 transition-colors duration-200 group relative"
              >

                <div class="flex justify-between items-start mb-2">
                  <h4 class="text-gray-800 font-medium">{{ expense.expense_type }}</h4>
                  <span 
                    class="px-2 py-1 rounded text-xs"
                    :class="getExpenseStatusClass(expense.status)"
                  >
                    {{ expense.status }}
                  </span>
                </div>
                <p class="text-gray-600 text-sm mb-2">{{ expense.description }}</p>
                <div class="grid grid-cols-2 gap-2 text-sm">
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Date:</span> {{ formatDate(expense.expense_date) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Amount:</span> {{ formatCurrency(expense.total_amount, expense.currency) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Employee:</span> {{ expense.employee_name }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Project:</span> {{ expense.project || 'N/A' }}
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Quotes Tab -->
          <div v-else-if="activeTab === 'quotes'">
            <div class="flex justify-between items-center mb-4">
              <h3 class="text-lg font-semibold text-gray-800">Quotes</h3>
              <button
                @click="createNew('Quote')"
                class="px-4 py-2 bg-gray-900 text-white rounded-md hover:bg-green-600 transition-colors duration-200 text-sm font-medium"
              >
                Create New Quote
              </button>
            </div>
            <div v-if="quotes.length === 0" class="text-center py-4">
              <p class="text-gray-500">No quotes found for this customer</p>
            </div>
            <div v-else class="space-y-4">
              <div 
                v-for="quote in quotes" 
                :key="quote.name"
                class="border border-gray-200 rounded-lg p-4 hover:border-gray-900 transition-colors duration-200 group relative"
              >


                <div class="flex justify-between items-start mb-2">
                  <h4 class="text-gray-800 font-medium">{{ quote.name }}</h4>
                  <span 
                    class="px-2 py-1 rounded text-xs"
                    :class="getQuoteStatusClass(quote.status)"
                  >
                    {{ quote.status }}
                  </span>
                </div>
                <p class="text-gray-600 text-sm mb-2">{{ quote.title || 'No description' }}</p>
                <div class="grid grid-cols-2 gap-2 text-sm">
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Date:</span> {{ formatDate(quote.transaction_date) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Amount:</span> {{ formatCurrency(quote.grand_total, quote.currency) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Valid Until:</span> {{ formatDate(quote.valid_till) }}
                  </div>
                  <div class="text-gray-600">
                    <span class="text-gray-900 font-medium">Items:</span> {{ quote.items ? quote.items.length : 0 }}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()
const customer = ref({})
const loading = ref(false)
const internalNotes = ref('')
const tasks = ref([])
const appointments = ref([])
const salesInvoices = ref([])
const timesheets = ref([])
const expenses = ref([])
const quotes = ref([])
const defaultCurrency = ref('USD')
const activeTab = ref('jobs') // Default active tab
const showMoreActions = ref(false)
const showCreateSubmenu = ref(false)
const showEditCustomer = ref(false)
const isEditing = ref(false)
const isSaving = ref(false)

// Customer form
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

// Notification system
const notification = ref({
  show: false,
  message: '',
  type: 'success' // 'success', 'error', 'info'
})

// Confirmation modal
const confirmationModal = ref({
  show: false,
  type: '', // 'delete', 'status'
  title: '',
  message: '',
  confirmText: '',
  action: null,
  data: null
})

// Show notification
const showNotification = (message, type = 'success') => {
  notification.value = {
    show: true,
    message,
    type
  }
  
  // Auto hide after 5 seconds
  setTimeout(() => {
    notification.value.show = false
  }, 5000)
}

// Show confirmation modal
const showConfirmationModal = (type, data = null) => {
  if (type === 'delete') {
    confirmationModal.value = {
      show: true,
      type: 'delete',
      title: 'Delete Customer',
      message: 'Are you sure you want to delete this customer? This action cannot be undone and all associated data will be permanently removed.',
      confirmText: 'Delete Customer',
      action: deleteCustomer,
      data
    }
  } else if (type === 'status') {
    const isCurrentlyDisabled = customer.value.disabled
    confirmationModal.value = {
      show: true,
      type: 'status',
      title: isCurrentlyDisabled ? 'Enable Customer' : 'Disable Customer',
      message: isCurrentlyDisabled 
        ? 'Are you sure you want to enable this customer? They will be able to place new orders and access their account.'
        : 'Are you sure you want to disable this customer? They will not be able to place new orders or access their account.',
      confirmText: isCurrentlyDisabled ? 'Enable Customer' : 'Disable Customer',
      action: toggleCustomerStatus,
      data
    }
  }
}

// Show delete confirmation for individual items
const showDeleteConfirmation = (itemType, item) => {
  const itemTypes = {
    task: { name: 'Task', title: 'task' },
    appointment: { name: 'Appointment', title: 'appointment' },
    invoice: { name: 'Sales Invoice', title: 'invoice' },
    timesheet: { name: 'Timesheet', title: 'timesheet' },
    expense: { name: 'Expense Claim', title: 'expense' },
    quote: { name: 'Quotation', title: 'quote' }
  }

  const typeInfo = itemTypes[itemType]
  
  confirmationModal.value = {
    show: true,
    type: 'delete',
    title: `Delete ${typeInfo.name}`,
    message: `Are you sure you want to delete this ${typeInfo.title}? This action cannot be undone.`,
    confirmText: `Delete ${typeInfo.name}`,
    action: () => performDelete(itemType, item),
    data: item
  }
}

// Confirm action from modal
const confirmAction = () => {
  if (confirmationModal.value.action) {
    confirmationModal.value.action(confirmationModal.value.data)
  }
  confirmationModal.value.show = false
}

// Perform delete for individual items
const performDelete = async (itemType, item) => {
  const deleteFunctions = {
    task: deleteTask,
    appointment: deleteAppointment,
    invoice: deleteInvoice,
    timesheet: deleteTimesheet,
    expense: deleteExpense,
    quote: deleteQuote
  }

  const deleteFunction = deleteFunctions[itemType]
  if (deleteFunction) {
    await deleteFunction(item)
  }
}

// Computed properties for filtered data
const filteredTasks = computed(() => {
  return tasks.value
});

const filteredAppointments = computed(() => {
  return appointments.value.filter(appointment => {
    return appointment.customer_name === customer.value.customer_name;
  });
});

// Computed property for total outstanding amount
const totalOutstanding = computed(() => {
  return salesInvoices.value.reduce((total, invoice) => {
    return total + (parseFloat(invoice.outstanding_amount) || 0);
  }, 0);
});

// Helper functions for address display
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

// Enhanced fetch customer function
const fetchCustomer = async () => {
  loading.value = true
  try {
    const customerName = route.params.customerId
    
    // Fetch customer details
    const response = await fetch(`/api/resource/Customer/${customerName}`, {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      }
    })

    if (response.ok) {
      const data = await response.json()
      customer.value = data.data
      
      // Fetch address data if customer has primary address
      if (customer.value.customer_primary_address) {
        await fetchCustomerAddressData(customer.value.customer_primary_address)
      }
      
      // Fetch primary contact data if customer has primary contact
      if (customer.value.customer_primary_contact) {
        await fetchCustomerContactData(customer.value.customer_primary_contact)
      }
      
      // Fetch associated data
      await Promise.all([
        fetchCustomerTasks(customerName),
        fetchCustomerAppointments(customerName),
        fetchSalesInvoices(customerName),
        fetchTimesheets(customerName),
        fetchExpenses(customerName),
        fetchQuotes(customerName)
      ])
    } else {
      console.error('Failed to fetch customer details')
    }
  } catch (error) {
    console.error('Error fetching customer:', error)
  } finally {
    loading.value = false
  }
}

// Fetch detailed address data using customer_primary_address
const fetchCustomerAddressData = async (addressName) => {
  try {
    const addressResponse = await fetch(`/api/resource/Address/${addressName}`, {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      }
    })

    if (addressResponse.ok) {
      const addressData = await addressResponse.json()
      customer.value.address_data = addressData.data
    } else {
      console.error('Failed to fetch address data')
    }
  } catch (error) {
    console.error('Error fetching address data:', error)
  }
}

// Fetch contact data using customer_primary_contact
const fetchCustomerContactData = async (contactName) => {
  try {
    const contactResponse = await fetch(`/api/resource/Contact/${contactName}`, {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      }
    })

    if (contactResponse.ok) {
      const contactData = await contactResponse.json()
      customer.value.contact_data = contactData.data
      
      // Extract mobile number from phone_nos child table
      if (contactData.data.phone_nos && contactData.data.phone_nos.length > 0) {
        const primaryMobile = contactData.data.phone_nos.find(phone => phone.is_primary_mobile_no === 1)
        if (primaryMobile) {
          customer.value.contact_data.mobile_no = primaryMobile.phone
        }
      }
      
      // Extract email from email_ids child table
      if (contactData.data.email_ids && contactData.data.email_ids.length > 0) {
        const primaryEmail = contactData.data.email_ids.find(email => email.is_primary === 1)
        if (primaryEmail) {
          customer.value.contact_data.email_id = primaryEmail.email_id
        }
      }
    } else {
      console.error('Failed to fetch contact data')
    }
  } catch (error) {
    console.error('Error fetching contact data:', error)
  }
}

// Alternative: Fetch all addresses linked to customer
const fetchAllCustomerAddresses = async (customerName) => {
  try {
    const addressResponse = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Address',
        filters: [
          ['Dynamic Link', 'link_doctype', '=', 'Customer'],
          ['Dynamic Link', 'link_name', '=', customerName]
        ],
        fields: [
          'name',
          'address_title',
          'address_type',
          'address_line1',
          'address_line2',
          'city',
          'state',
          'country',
          'pincode',
          'is_primary_address',
          'phone',
          'email_id'
        ],
        order_by: 'is_primary_address desc'
      })
    })

    if (addressResponse.ok) {
      const addressesData = await addressResponse.json()
      if (addressesData.message && addressesData.message.length > 0) {
        // Set primary address or first address as the main one
        const primaryAddress = addressesData.message.find(addr => addr.is_primary_address) || addressesData.message[0]
        customer.value.address_data = primaryAddress
      }
    }
  } catch (error) {
    console.error('Error fetching customer addresses:', error)
  }
}

// Fetch quotes for customer
const fetchQuotes = async (customerName) => {
  try {
    const response = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Quotation',
        filters: [
          ['party_name', '=', customerName]
        ],
        fields: ['*'],
        limit: 50
      })
    })

    if (response.ok) {
      const data = await response.json()
      quotes.value = data.message || []
    } else {
      console.error('Failed to fetch quotes')
    }
  } catch (error) {
    console.error('Error fetching quotes:', error)
  }
}

// Fetch sales invoices for customer
const fetchSalesInvoices = async (customerName) => {
  try {
    const response = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Sales Invoice',
        filters: [
          ['customer', '=', customerName]
        ],
        fields: [
          'name',
          'posting_date',
          'due_date',
          'grand_total',
          'outstanding_amount',
          'status',
          'currency',
          'company'
        ],
        order_by: 'posting_date desc',
        limit: 20
      })
    })

    if (response.ok) {
      const data = await response.json()
      salesInvoices.value = data.message || []
    } else {
      console.error('Failed to fetch sales invoices')
    }
  } catch (error) {
    console.error('Error fetching sales invoices:', error)
  }
}

// Fetch tasks for customer
const fetchCustomerTasks = async (customerName) => {
  try {
    const response = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Task',
        filters: [
          ['custom_customer', '=', customerName]
        ],
        fields: ['*'],
        limit: 50
      })
    })

    if (response.ok) {
      const data = await response.json()
      tasks.value = data.message || []
    } else {
      console.error('Failed to fetch tasks')
    }
  } catch (error) {
    console.error('Error fetching tasks:', error)
  }
}

// Fetch appointments for customer
const fetchCustomerAppointments = async (customerName) => {
  try {
    const response = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Appointment',
        filters: [
          ['customer_name', '=', customerName]
        ],
        fields: ['*'],
        limit: 50
      })
    })

    if (response.ok) {
      const data = await response.json()
      appointments.value = data.message || []
    } else {
      console.error('Failed to fetch appointments')
    }
  } catch (error) {
    console.error('Error fetching appointments:', error)
  }
}

// Fetch timesheets for customer
const fetchTimesheets = async (customerName) => {
  try {
    const response = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Timesheet',
        filters: [
          ['customer', '=', customerName]
        ],
        fields: ['*'],
        limit: 50
      })
    })

    if (response.ok) {
      const data = await response.json()
      timesheets.value = data.message || []
    } else {
      console.error('Failed to fetch timesheets')
    }
  } catch (error) {
    console.error('Error fetching timesheets:', error)
  }
}

// Fetch expenses for customer
const fetchExpenses = async (customerName) => {
  try {
    const response = await fetch('/api/method/frappe.client.get_list', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        doctype: 'Payment Entry',
        filters: [
          ['party_name', '=', customerName]
        ],
        fields: ['*'],
        limit: 50
      })
    })

    if (response.ok) {
      const data = await response.json()
      expenses.value = data.message || []
    } else {
      console.error('Failed to fetch expenses')
    }
  } catch (error) {
    console.error('Error fetching expenses:', error)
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

// Parse customer name into first and last name
const parseCustomerName = (customerName) => {
  if (!customerName) return { firstName: '', lastName: '' }
  
  const nameParts = customerName.trim().split(' ')
  
  if (nameParts.length === 1) {
    return { firstName: nameParts[0], lastName: '' }
  } else {
    const firstName = nameParts[0]
    const lastName = nameParts.slice(1).join(' ')
    return { firstName, lastName }
  }
}

// Edit customer using modal
const editCustomer = () => {
  isEditing.value = true
  showEditCustomer.value = true
  
  // Parse customer name into first and last name
  const { firstName, lastName } = parseCustomerName(customer.value.customer_name)
  
  // Populate form with current customer data
  customerForm.value = {
    salutation: customer.value.salutation || '',
    first_name: firstName,
    last_name: lastName,
    company_name: customer.value.company_name || '',
    mobile_no: customer.value.contact_data?.mobile_no || customer.value.mobile_no || '',
    email_id: customer.value.contact_data?.email_id || customer.value.email_id || '',
    customer_type: customer.value.customer_type || 'Individual',
    address_line1: customer.value.address_data?.address_line1 || '',
    address_line2: customer.value.address_data?.address_line2 || '',
    city: customer.value.address_data?.city || '',
    state: customer.value.address_data?.state || '',
    country: customer.value.address_data?.country || 'United States',
    pincode: customer.value.address_data?.pincode || '',
    territory: customer.value.territory || '',
    disabled: customer.value.disabled || 0
  }
}

// Edit properties (opens the same modal)
const editProperties = () => {
  editCustomer()
}

// Edit contacts (opens the same modal)
const editContacts = () => {
  editCustomer()
}

// Save customer (both create and update)
const saveCustomer = async () => {
  isSaving.value = true
  try {
    if (isEditing.value) {
      // Update existing customer
      await updateCustomer()
    } else {
      // Create new customer
      await createCustomer()
    }
  } catch (error) {
    console.error('Error saving customer:', error)
    showNotification('Error saving customer: ' + error.message, 'error')
  } finally {
    isSaving.value = false
  }
}

// Update existing customer
const updateCustomer = async () => {
  try {
    // Determine customer name
    let customerName = ''
    if (customerForm.value.customer_type === 'Company' && customerForm.value.company_name) {
      customerName = customerForm.value.company_name
    } else {
      customerName = `${customerForm.value.first_name} ${customerForm.value.last_name}`.trim()
    }

    if (!customerName) {
      showNotification('Please provide either company name or first and last name', 'error')
      return
    }

    // Prepare customer data for update
    const customerData = {
      doctype: 'Customer',
      name: customer.value.name, // Use existing customer name
      customer_name: customerName,
      customer_type: customerForm.value.customer_type,
      salutation: customerForm.value.salutation,
      territory: customerForm.value.territory,
      disabled: customerForm.value.disabled
    }

    // Update customer
    const customerResponse = await fetch(`/api/resource/Customer/${customer.value.name}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify(customerData)
    })

    if (!customerResponse.ok) {
      const errorData = await customerResponse.json()
      throw new Error(errorData.message || 'Failed to update customer')
    }

    // Update primary contact if contact data is provided
    if (customerForm.value.mobile_no || customerForm.value.email_id) {
      await updateCustomerContact(customer.value.name)
    }

    // Update address if address data is provided
    if (customerForm.value.address_line1 || customerForm.value.city) {
      await updateCustomerAddress(customer.value.name)
    }

    // Refresh customer data
    await fetchCustomer()
    cancelEdit()
    showNotification('Customer updated successfully!', 'success')
  } catch (error) {
    console.error('Error updating customer:', error)
    throw error
  }
}

// Update customer contact
const updateCustomerContact = async (customerNameId) => {
  try {
    // First check if customer already has a primary contact
    let contactName = customer.value.customer_primary_contact
    
    // Prepare phone_nos child table
    const phoneNos = []
    if (customerForm.value.mobile_no) {
      phoneNos.push({
        phone: customerForm.value.mobile_no,
        is_primary_mobile_no: 1,
        is_primary_phone: 0
      })
    }

    // Prepare email_ids child table
    const emailIds = []
    if (customerForm.value.email_id) {
      emailIds.push({
        email_id: customerForm.value.email_id,
        is_primary: 1
      })
    }

    const contactData = {
      doctype: 'Contact',
      first_name: customerForm.value.first_name,
      last_name: customerForm.value.last_name,
      salutation: customerForm.value.salutation,
      is_primary_contact: 1,
      phone_nos: phoneNos,
      email_ids: emailIds,
      links: [{
        link_doctype: 'Customer',
        link_name: customerNameId
      }]
    }

    let contactResponse
    if (contactName) {
      // Update existing contact
      contactResponse = await fetch(`/api/resource/Contact/${contactName}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': await getCSRFToken()
        },
        body: JSON.stringify(contactData)
      })
    } else {
      // Create new contact
      contactResponse = await fetch('/api/method/frappe.client.insert', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': await getCSRFToken()
        },
        body: JSON.stringify({
          doc: contactData
        })
      })

      if (contactResponse.ok) {
        const contactResult = await contactResponse.json()
        contactName = contactResult.message.name

        // Link the contact back to customer's primary contact field
        await fetch('/api/method/frappe.client.set_value', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'X-Frappe-CSRF-Token': await getCSRFToken()
          },
          body: JSON.stringify({
            doctype: 'Customer',
            name: customerNameId,
            fieldname: 'customer_primary_contact',
            value: contactName
          })
        })
      }
    }

    if (!contactResponse.ok) {
      const errorData = await contactResponse.json()
      throw new Error(errorData.message || 'Failed to save contact')
    }
  } catch (error) {
    console.error('Error updating contact:', error)
    throw error
  }
}

// Update customer address
const updateCustomerAddress = async (customerNameId) => {
  try {
    // First check if customer already has a primary address
    let addressName = customer.value.customer_primary_address
    
    const addressData = {
      doctype: 'Address',
      address_title: customerForm.value.company_name || `${customerForm.value.first_name} ${customerForm.value.last_name}`,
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

    let addressResponse
    if (addressName) {
      // Update existing address
      addressResponse = await fetch(`/api/resource/Address/${addressName}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': await getCSRFToken()
        },
        body: JSON.stringify(addressData)
      })
    } else {
      // Create new address
      addressResponse = await fetch('/api/method/frappe.client.insert', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': await getCSRFToken()
        },
        body: JSON.stringify({
          doc: addressData
        })
      })

      if (addressResponse.ok) {
        const addressResult = await addressResponse.json()
        addressName = addressResult.message.name

        // Link the address back to customer's primary address field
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
    }

    if (!addressResponse.ok) {
      const errorData = await addressResponse.json()
      throw new Error(errorData.message || 'Failed to save address')
    }
  } catch (error) {
    console.error('Error updating address:', error)
    throw error
  }
}

// Create new customer (for reference, though not used in detail page)
const createCustomer = async () => {
  // This function is kept for reference but won't be used in the detail page
  // The detail page only handles updates, not creation of new customers
  console.log('Create customer function - not used in detail page')
}

// Cancel editing
const cancelEdit = () => {
  showEditCustomer.value = false
  isEditing.value = false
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

// Action Functions
const toggleCustomerStatus = async () => {
  try {
    const response = await fetch(`/api/resource/Customer/${customer.value.name}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': await getCSRFToken()
      },
      body: JSON.stringify({
        disabled: !customer.value.disabled
      })
    })

    if (response.ok) {
      customer.value.disabled = !customer.value.disabled
      showNotification(
        `Customer ${customer.value.disabled ? 'disabled' : 'enabled'} successfully`,
        'success'
      )
    } else {
      showNotification('Failed to update customer status', 'error')
    }
  } catch (error) {
    console.error('Error updating customer status:', error)
    showNotification('Error updating customer status', 'error')
  }
}

const deleteCustomer = async () => {
  try {
    const response = await fetch(`/api/resource/Customer/${customer.value.name}`, {
      method: 'DELETE',
      headers: {
        'X-Frappe-CSRF-Token': await getCSRFToken()
      }
    })

    if (response.ok) {
      showNotification('Customer deleted successfully', 'success')
      setTimeout(() => {
        router.back()
      }, 1500)
    } else {
      showNotification('Failed to delete customer', 'error')
    }
  } catch (error) {
    console.error('Error deleting customer:', error)
    showNotification('Error deleting customer', 'error')
  }
}

const createNew = (type) => {
  const routes = {
    'Request': '/crm/issues',
    'Quote': '/crm/quotes',
    'Job': '/crm/tasks',
    'Invoice': '/crm/invoices',
    'Collect Payment': '/crm/expenses',
    'Task': '/crm/timesheets',
    'Calendar Event': '/crm/schedules'
  }
  
  if (routes[type]) {
    window.open(routes[type], '_blank')
  }
  
  // Close dropdowns
  showMoreActions.value = false
  showCreateSubmenu.value = false
}

// Helper functions
const getStatusClass = (status) => {
  const statusClasses = {
    'Open': 'bg-blue-100 text-blue-800',
    'Working': 'bg-yellow-100 text-yellow-800',
    'Completed': 'bg-green-100 text-green-800',
    'Cancelled': 'bg-red-100 text-red-800',
    'Overdue': 'bg-orange-100 text-orange-800'
  }
  return statusClasses[status] || 'bg-gray-100 text-gray-800'
}

const getAppointmentStatusClass = (status) => {
  const statusClasses = {
    'Scheduled': 'bg-blue-100 text-blue-800',
    'Confirmed': 'bg-green-100 text-green-800',
    'Cancelled': 'bg-red-100 text-red-800',
    'Unverified': 'bg-yellow-100 text-yellow-800',
    'Completed': 'bg-purple-100 text-purple-800'
  }
  return statusClasses[status] || 'bg-gray-100 text-gray-800'
}

const getInvoiceStatusClass = (status) => {
  const statusClasses = {
    'Draft': 'bg-gray-100 text-gray-800',
    'Submitted': 'bg-blue-100 text-blue-800',
    'Paid': 'bg-green-100 text-green-800',
    'Partly Paid': 'bg-yellow-100 text-yellow-800',
    'Unpaid': 'bg-orange-100 text-orange-800',
    'Overdue': 'bg-red-100 text-red-800',
    'Cancelled': 'bg-red-100 text-red-800'
  }
  return statusClasses[status] || 'bg-gray-100 text-gray-800'
}

const getTimesheetStatusClass = (status) => {
  const statusClasses = {
    'Draft': 'bg-gray-100 text-gray-800',
    'Submitted': 'bg-blue-100 text-blue-800',
    'Approved': 'bg-green-100 text-green-800',
    'Billed': 'bg-purple-100 text-purple-800',
    'Payslip': 'bg-yellow-100 text-yellow-800'
  }
  return statusClasses[status] || 'bg-gray-100 text-gray-800'
}

const getExpenseStatusClass = (status) => {
  const statusClasses = {
    'Draft': 'bg-gray-100 text-gray-800',
    'Submitted': 'bg-blue-100 text-blue-800',
    'Approved': 'bg-green-100 text-green-800',
    'Paid': 'bg-purple-100 text-purple-800',
    'Rejected': 'bg-red-100 text-red-800'
  }
  return statusClasses[status] || 'bg-gray-100 text-gray-800'
}

const getQuoteStatusClass = (status) => {
  const statusClasses = {
    'Draft': 'bg-gray-100 text-gray-800',
    'Submitted': 'bg-blue-100 text-blue-800',
    'Ordered': 'bg-green-100 text-green-800',
    'Lost': 'bg-red-100 text-red-800',
    'Cancelled': 'bg-red-100 text-red-800'
  }
  return statusClasses[status] || 'bg-gray-100 text-gray-800'
}

const formatDate = (dateString) => {
  if (!dateString) return 'N/A'
  return new Date(dateString).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

const formatDateTime = (dateTimeString) => {
  if (!dateTimeString) return 'N/A'
  return new Date(dateTimeString).toLocaleString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}

const formatCurrency = (amount, currency = 'USD') => {
  if (amount === null || amount === undefined) return 'N/A'
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: currency,
    minimumFractionDigits: 2
  }).format(amount)
}

const viewInvoice = (invoiceName) => {
  window.open(`/app/sales-invoice/${invoiceName}`, '_blank')
}

onMounted(() => {
  fetchCustomer()
})
</script>