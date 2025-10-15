<template>
  <div class="min-h-screen bg-gray-50 py-6">
    <div class="max-w-7xl mx-auto px-4">
      <!-- Header -->
      <div class="flex justify-between items-center mb-6">
        <h2 class="text-2xl font-bold text-gray-900">Appointment Calendar</h2>
        <div class="flex items-center space-x-4">
          <!-- View Selector Dropdown -->
          <div class="relative">
            <button
              @click="showViewDropdown = !showViewDropdown"
              class="flex items-center space-x-2 px-4 py-2 border border-[#8acc33] rounded-md bg-white text-[#8acc33] hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent transition-colors duration-200 shadow-sm"
            >
              <span>{{ activeTab === 'calendar' ? 'Calendar View' : 'List View' }}</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            
            <!-- Dropdown Menu -->
            <div
              v-if="showViewDropdown"
              class="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg border border-gray-200 z-50"
            >
              <div class="py-1">
                <button
                  @click="setActiveView('calendar')"
                  :class="[
                    'w-full text-left px-4 py-2 text-sm transition-colors duration-200',
                    activeTab === 'calendar'
                      ? 'bg-[#8acc33] text-white font-medium'
                      : 'text-gray-700 hover:bg-gray-100'
                  ]"
                >
                  Calendar View
                </button>
                <button
                  @click="setActiveView('list')"
                  :class="[
                    'w-full text-left px-4 py-2 text-sm transition-colors duration-200',
                    activeTab === 'list'
                      ? 'bg-[#8acc33] text-white font-medium'
                      : 'text-gray-700 hover:bg-gray-100'
                  ]"
                >
                  List View
                </button>
              </div>
            </div>
          </div>

          <!-- Add Appointment Button -->
          <button 
            @click="showNewAppointmentModal = true"
            class="border border-[#8acc33] text-[#8acc33] bg-white hover:bg-gray-100 px-4 py-2 rounded-md font-medium transition-colors duration-200 flex items-center space-x-2 shadow-sm"
          >
            <span>+</span>
            <span>New Appointment</span>
          </button>
        </div>
      </div>

      <!-- Calendar View -->
      <div v-if="activeTab === 'calendar'" class="bg-white rounded-lg shadow-sm border border-gray-200 overflow-hidden">
        <FullCalendar
          ref="calendarRef"
          :options="calendarOptions"
        />
      </div>

      <!-- List View -->
      <div v-if="activeTab === 'list'" class="bg-white rounded-lg shadow-sm border border-gray-200 overflow-hidden">
        <div class="px-6 py-4 border-b border-gray-200 bg-gray-50">
          <h3 class="text-lg font-medium text-gray-900">Appointments List</h3>
          <p class="mt-1 text-sm text-gray-600">All your appointments in a list format</p>
        </div>
        
        <!-- Filters -->
        <div class="px-6 py-4 border-b border-gray-200 bg-white">
          <div class="flex flex-wrap gap-4 items-center">
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Status</label>
              <select 
                v-model="listFilters.status"
                class="px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
              >
                <option value="">All Status</option>
                <option value="Open">Open</option>
                <option value="Scheduled">Scheduled</option>
                <option value="Unverified">Unverified</option>
                <option value="Cancelled">Cancelled</option>
              </select>
            </div>
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Date Range</label>
              <select 
                v-model="listFilters.dateRange"
                class="px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
              >
                <option value="all">All Dates</option>
                <option value="today">Today</option>
                <option value="week">This Week</option>
                <option value="month">This Month</option>
              </select>
            </div>
            <div class="flex-1 min-w-[200px]">
              <label class="block text-sm font-medium text-gray-700 mb-1">Search</label>
              <input 
                type="text" 
                v-model="listFilters.search"
                placeholder="Search by customer name, email, or phone..."
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900 placeholder-gray-500"
              >
            </div>
          </div>
        </div>

        <!-- Appointments List -->
        <div class="overflow-x-auto">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">
                  Customer
                </th>
                <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">
                  Contact
                </th>
                <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">
                  Date & Time
                </th>
                <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">
                  Duration
                </th>
                <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">
                  Status
                </th>
                <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">
                  Actions
                </th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <tr 
                v-for="appointment in filteredAppointments" 
                :key="appointment.name"
                class="hover:bg-gray-100 transition-colors duration-150"
              >
                <td class="px-6 py-4 whitespace-nowrap">
                  <div class="flex items-center">
                    <div class="flex-shrink-0 h-10 w-10 bg-[#8acc33] rounded-full flex items-center justify-center">
                      <span class="text-white font-medium text-sm">
                        {{ getInitials(appointment.customer_name) }}
                      </span>
                    </div>
                    <div class="ml-4">
                      <div class="text-sm font-medium text-gray-900">
                        {{ appointment.customer_name }}
                      </div>
                      <div class="text-sm text-gray-600">
                        {{ appointment.appointment_with }}
                      </div>
                    </div>
                  </div>
                </td>
                <td class="px-6 py-4 whitespace-nowrap">
                  <div class="text-sm text-gray-900">{{ appointment.customer_email }}</div>
                  <div class="text-sm text-gray-600">{{ appointment.customer_phone_number }}</div>
                </td>
                <td class="px-6 py-4 whitespace-nowrap">
                  <div class="text-sm text-gray-900">
                    {{ formatDate(appointment.scheduled_time) }}
                  </div>
                  <div class="text-sm text-gray-600">
                    {{ formatTime(appointment.scheduled_time) }} - {{ formatTime(appointment.custom_scheduled_end_time) }}
                  </div>
                </td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                  {{ calculateDuration(appointment.scheduled_time, appointment.custom_scheduled_end_time) }}
                </td>
                <td class="px-6 py-4 whitespace-nowrap">
                  <span :class="statusBadgeClasses(appointment.status)" class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium">
                    {{ appointment.status }}
                  </span>
                </td>
                <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                  <div class="flex space-x-2">
                    <button 
                      @click="viewAppointmentDetails(appointment)"
                      class="text-[#8acc33] hover:text-[#a8e64c] transition-colors duration-200"
                    >
                      View
                    </button>
                    <button 
                      @click="editAppointmentFromList(appointment)"
                      class="text-[#8acc33] hover:text-[#a8e64c] transition-colors duration-200"
                    >
                      Edit
                    </button>
                    <button 
                      @click="deleteAppointmentFromList(appointment)"
                      class="text-[#ef4444] hover:text-[#f87171] transition-colors duration-200"
                    >
                      Delete
                    </button>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
          
          <!-- Empty State -->
          <div 
            v-if="filteredAppointments.length === 0" 
            class="text-center py-12"
          >
            <div class="text-gray-500 mb-4">
              <svg class="mx-auto h-12 w-12" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
            </div>
            <h3 class="text-lg font-medium text-gray-900 mb-2">No appointments found</h3>
            <p class="text-gray-600 mb-4">Try adjusting your search or filter criteria</p>
            <button 
              @click="showNewAppointmentModal = true"
              class="border border-[#8acc33] text-[#8acc33] bg-white hover:bg-gray-100 px-4 py-2 rounded-md font-medium transition-colors duration-200 shadow-sm"
            >
              Create New Appointment
            </button>
          </div>
        </div>
      </div>

      <!-- New Appointment Modal -->
      <div 
        v-if="showNewAppointmentModal" 
        class="fixed inset-0 bg-black bg-opacity-40 flex items-center justify-center z-50 p-4"
        @click="showNewAppointmentModal = false"
      >
        <div 
          class="bg-white rounded-lg shadow-lg w-full max-w-2xl max-h-[90vh] overflow-y-auto border border-gray-200"
          @click.stop
        >
          <div class="p-6 border-b border-gray-200 bg-gray-50">
            <h3 class="text-xl font-semibold text-gray-900">Create New Appointment</h3>
          </div>
          <form @submit.prevent="createAppointment" class="p-6 space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <!-- Customer Selection Dropdown -->
              <div class="md:col-span-2">
                <label class="block text-sm font-medium text-gray-700 mb-2">Select Customer *</label>
                <select 
                  v-model="selectedCustomer"
                  @change="onCustomerSelect"
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
                  <option value="">Select a customer...</option>
                  <option 
                    v-for="customer in customers" 
                    :key="customer.name" 
                    :value="customer"
                  >
                    {{ customer.customer_name }} ({{ customer.customer_type }})
                  </option>
                </select>
              </div>
              
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Customer Name *</label>
                <input 
                  type="text" 
                  v-model="newAppointment.customer_name" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900 placeholder-gray-500"
                  placeholder="Customer name will auto-fill"
                  readonly
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Customer Email *</label>
                <input 
                  type="email" 
                  v-model="newAppointment.customer_email" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900 placeholder-gray-500"
                  placeholder="Email will auto-fill"
                  readonly
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Customer Phone *</label>
                <input 
                  type="text" 
                  v-model="newAppointment.customer_phone_number" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900 placeholder-gray-500"
                  placeholder="Phone will auto-fill"
                  readonly
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Appointment With</label>
                <select 
                  v-model="newAppointment.appointment_with"
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
                  <option value="Lead">Lead</option>
                  <option value="Customer">Customer</option>
                  <option value="Partner">Partner</option>
                </select>
              </div>
            </div>
            
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Appointment Details *</label>
              <textarea 
                v-model="newAppointment.customer_details" 
                required
                rows="3"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900 placeholder-gray-500"
                placeholder="Enter appointment details"
              ></textarea>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Start Date & Time *</label>
                <input 
                  type="datetime-local" 
                  v-model="newAppointment.scheduled_time" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">End Date & Time *</label>
                <input 
                  type="datetime-local" 
                  v-model="newAppointment.custom_scheduled_end_time" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
              </div>
            </div>
            
            <div class="flex justify-end space-x-3 pt-6 border-t border-gray-200">
              <button 
                type="button" 
                @click="showNewAppointmentModal = false"
                class="px-6 py-2 border border-gray-300 text-gray-600 bg-white hover:bg-gray-100 rounded-md font-medium transition-colors duration-200 shadow-sm"
              >
                Cancel
              </button>
              <button 
                type="submit"
                class="px-6 py-2 border border-[#8acc33] text-[#8acc33] bg-white hover:bg-gray-100 rounded-md font-medium transition-colors duration-200 shadow-sm"
              >
                Create Appointment
              </button>
            </div>
          </form>
        </div>
      </div>

      <!-- Appointment Details Modal -->
      <div 
        v-if="selectedAppointment" 
        class="fixed inset-0 bg-black bg-opacity-40 flex items-center justify-center z-50 p-4"
        @click="selectedAppointment = null"
      >
        <div 
          class="bg-white rounded-lg shadow-lg w-full max-w-2xl max-h-[90vh] overflow-y-auto border border-gray-200"
          @click.stop
        >
          <div class="p-6 border-b border-gray-200 bg-gray-50">
            <h3 class="text-xl font-semibold text-gray-900">Appointment Details</h3>
          </div>
          <div class="p-6 space-y-4">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Customer Name</label>
                <p class="text-gray-900 font-medium">{{ selectedAppointment.customer_name }}</p>
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
                <p class="text-gray-900">{{ selectedAppointment.customer_email }}</p>
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Phone</label>
                <p class="text-gray-900">{{ selectedAppointment.customer_phone_number }}</p>
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Appointment With</label>
                <p class="text-gray-900">{{ selectedAppointment.appointment_with }}</p>
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Start Time</label>
                <p class="text-gray-900">{{ formatDateTime(selectedAppointment.scheduled_time) }}</p>
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">End Time</label>
                <p class="text-gray-900">{{ formatDateTime(selectedAppointment.custom_scheduled_end_time) }}</p>
              </div>
            </div>
            
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Details</label>
              <p class="text-gray-900 bg-gray-50 p-3 rounded-md">{{ selectedAppointment.customer_details }}</p>
            </div>
            
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Status</label>
              <span :class="statusBadgeClasses(selectedAppointment.status)" class="inline-flex items-center px-3 py-1 rounded-full text-sm font-medium">
                {{ selectedAppointment.status }}
              </span>
            </div>
          </div>
          <div class="flex justify-end space-x-3 p-6 border-t border-gray-200 bg-gray-50">
            <button 
              @click="editAppointment(selectedAppointment)"
              class="px-4 py-2 border border-[#8acc33] text-[#8acc33] bg-white hover:bg-gray-100 rounded-md font-medium transition-colors duration-200 shadow-sm"
            >
              Edit
            </button>
            <button 
              @click="deleteAppointment(selectedAppointment)"
              class="px-4 py-2 border border-[#ef4444] text-[#ef4444] bg-white hover:bg-gray-100 rounded-md font-medium transition-colors duration-200 shadow-sm"
            >
              Delete
            </button>
            <button 
              @click="selectedAppointment = null"
              class="px-4 py-2 border border-gray-300 text-gray-600 bg-white hover:bg-gray-100 rounded-md font-medium transition-colors duration-200 shadow-sm"
            >
              Close
            </button>
          </div>
        </div>
      </div>

      <!-- Edit Appointment Modal -->
      <div 
        v-if="editingAppointment" 
        class="fixed inset-0 bg-black bg-opacity-40 flex items-center justify-center z-50 p-4"
        @click="editingAppointment = null"
      >
        <div 
          class="bg-white rounded-lg shadow-lg w-full max-w-2xl max-h-[90vh] overflow-y-auto border border-gray-200"
          @click.stop
        >
          <div class="p-6 border-b border-gray-200 bg-gray-50">
            <h3 class="text-xl font-semibold text-gray-900">Edit Appointment</h3>
          </div>
          <form @submit.prevent="updateAppointment" class="p-6 space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Customer Name *</label>
                <input 
                  type="text" 
                  v-model="editingAppointment.customer_name" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Customer Email *</label>
                <input 
                  type="email" 
                  v-model="editingAppointment.customer_email" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Customer Phone *</label>
                <input 
                  type="text" 
                  v-model="editingAppointment.customer_phone_number" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Appointment With</label>
                <select 
                  v-model="editingAppointment.appointment_with"
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
                  <option value="Lead">Lead</option>
                  <option value="Customer">Customer</option>
                  <option value="Partner">Partner</option>
                </select>
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Start Date & Time *</label>
                <input 
                  type="datetime-local" 
                  v-model="editingAppointment.scheduled_time" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">End Date & Time *</label>
                <input 
                  type="datetime-local" 
                  v-model="editingAppointment.custom_scheduled_end_time" 
                  required
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
              </div>
            </div>
            
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Appointment Details *</label>
              <textarea 
                v-model="editingAppointment.customer_details" 
                required
                rows="3"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
              ></textarea>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Status</label>
                <select 
                  v-model="editingAppointment.status"
                  class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-[#8acc33] focus:border-transparent bg-white text-gray-900"
                >
                  <option value="Open">Open</option>
                  <option value="Scheduled">Scheduled</option>
                  <option value="Unverified">Unverified</option>
                  <option value="Cancelled">Cancelled</option>
                </select>
              </div>
            </div>
            
            <div class="flex justify-end space-x-3 pt-6 border-t border-gray-200">
              <button 
                type="button" 
                @click="editingAppointment = null"
                class="px-6 py-2 border border-gray-300 text-gray-600 bg-white hover:bg-gray-100 rounded-md font-medium transition-colors duration-200 shadow-sm"
              >
                Cancel
              </button>
              <button 
                type="submit"
                class="px-6 py-2 border border-[#8acc33] text-[#8acc33] bg-white hover:bg-gray-100 rounded-md font-medium transition-colors duration-200 shadow-sm"
              >
                Update Appointment
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import FullCalendar from '@fullcalendar/vue3'
import dayGridPlugin from '@fullcalendar/daygrid'
import timeGridPlugin from '@fullcalendar/timegrid'
import interactionPlugin from '@fullcalendar/interaction'

export default {
  name: 'AppointmentCalendar',
  components: {
    FullCalendar
  },
  data() {
    return {
      activeTab: 'calendar',
      showViewDropdown: false,
      appointments: [],
      showNewAppointmentModal: false,
      selectedAppointment: null,
      editingAppointment: null,
      customers: [],
      selectedCustomer: null,
      listFilters: {
        status: '',
        dateRange: 'all',
        search: ''
      },
      currentPage: 1,
      itemsPerPage: 10,
      newAppointment: {
        customer_name: '',
        customer_email: '',
        customer_phone_number: '',
        customer_details: '',
        scheduled_time: '',
        custom_scheduled_end_time: '',
        appointment_with: 'Lead',
        status: 'Open'
      },
      calendarOptions: {
        plugins: [dayGridPlugin, timeGridPlugin, interactionPlugin],
        initialView: 'dayGridMonth',
        headerToolbar: {
          left: 'prev,next today',
          center: 'title',
          right: 'dayGridMonth,timeGridWeek,timeGridDay'
        },
        events: [],
        editable: true,
        selectable: true,
        selectMirror: true,
        droppable: true,
        eventClick: this.handleEventClick,
        eventDrop: this.handleEventDrop,
        eventResize: this.handleEventResize,
        eventDidMount: this.handleEventDidMount,
        select: this.handleDateSelect,
        height: 'auto',
        eventTimeFormat: {
          hour: '2-digit',
          minute: '2-digit',
          hour12: true
        },
        dayMaxEvents: 3,
        views: {
          dayGridMonth: {
            dayMaxEventRows: 3,
          },
          timeGridWeek: {
            allDaySlot: false,
          },
          timeGridDay: {
            allDaySlot: false,
          }
        },
        eventResizableFromStart: true,
        selectable: true,
        selectMirror: true,
        selectOverlap: false,
        slotMinTime: '06:00:00',
        slotMaxTime: '22:00:00',
        expandRows: true,
        stickyHeaderDates: true,
        nowIndicator: true
      }
    }
  },
  computed: {
    filteredAppointments() {
      let filtered = this.appointments;

      // Filter by status
      if (this.listFilters.status) {
        filtered = filtered.filter(appointment => 
          appointment.status === this.listFilters.status
        );
      }

      // Filter by date range
      if (this.listFilters.dateRange !== 'all') {
        const now = new Date();
        filtered = filtered.filter(appointment => {
          const appointmentDate = new Date(appointment.scheduled_time);
          
          switch (this.listFilters.dateRange) {
            case 'today':
              return appointmentDate.toDateString() === now.toDateString();
            case 'week':
              const startOfWeek = new Date(now);
              startOfWeek.setDate(now.getDate() - now.getDay());
              startOfWeek.setHours(0, 0, 0, 0);
              const endOfWeek = new Date(startOfWeek);
              endOfWeek.setDate(startOfWeek.getDate() + 6);
              endOfWeek.setHours(23, 59, 59, 999);
              return appointmentDate >= startOfWeek && appointmentDate <= endOfWeek;
            case 'month':
              return appointmentDate.getMonth() === now.getMonth() && 
                     appointmentDate.getFullYear() === now.getFullYear();
            default:
              return true;
          }
        });
      }

      // Filter by search
      if (this.listFilters.search) {
        const searchLower = this.listFilters.search.toLowerCase();
        filtered = filtered.filter(appointment =>
          appointment.customer_name.toLowerCase().includes(searchLower) ||
          appointment.customer_email.toLowerCase().includes(searchLower) ||
          appointment.customer_phone_number.includes(this.listFilters.search)
        );
      }

      // Sort by date (most recent first)
      return filtered.sort((a, b) => 
        new Date(b.scheduled_time) - new Date(a.scheduled_time)
      );
    }
  },
  mounted() {
    this.fetchAppointments();
    this.fetchCustomers()
    // Close dropdown when clicking outside
    document.addEventListener('click', this.handleClickOutside);
  },
  beforeUnmount() {
    document.removeEventListener('click', this.handleClickOutside);
  },
  methods: {
    setActiveView(view) {
      this.activeTab = view;
      this.showViewDropdown = false;
    },
    
    handleClickOutside(event) {
      if (!event.target.closest('.relative')) {
        this.showViewDropdown = false;
      }
    },

    // Fetch customers from Customer doctype
  async fetchCustomers() {
    try {
      const response = await fetch('/api/method/frappe.client.get_list', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': this.getCSRFToken()
        },
        body: JSON.stringify({
          doctype: 'Customer',
          fields: ['name', 'customer_name', 'customer_type', 'mobile_no', 'email_id'],
          limit_page_length: 1000,
          order_by: 'customer_name asc'
        })
      });
      
      if (response.ok) {
        const result = await response.json();
        this.customers = result.message || [];
      } else {
        console.error('Failed to fetch customers');
      }
    } catch (error) {
      console.error('Error fetching customers:', error);
    }
  },

  // Handle customer selection
  onCustomerSelect() {
    if (this.selectedCustomer) {
      // Auto-populate the fields
      this.newAppointment.customer_name = this.selectedCustomer.customer_name;
      this.newAppointment.customer_email = this.selectedCustomer.email_id || '';
      this.newAppointment.customer_phone_number = this.selectedCustomer.mobile_no || '';
      
      // Set the custom_customer field (you mentioned this field)
      this.newAppointment.custom_customer = this.selectedCustomer.name;
    } else {
      // Clear fields if no customer selected
      this.newAppointment.customer_name = '';
      this.newAppointment.customer_email = '';
      this.newAppointment.customer_phone_number = '';
      this.newAppointment.custom_customer = '';
    }
  },
    
    async fetchAppointments() {
      try {
        const response = await fetch('/api/method/frappe.client.get_list', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'X-Frappe-CSRF-Token': this.getCSRFToken()
          },
          body: JSON.stringify({
            doctype: 'Appointment',
            fields: ['*'],
            limit_page_length: 100,
            order_by: 'scheduled_time desc'
          })
        });
        
        if (response.ok) {
          const result = await response.json();
          this.appointments = result.message || [];
          this.updateCalendarEvents();
        } else {
          console.error('Failed to fetch appointments');
          this.useSampleData();
        }
      } catch (error) {
        console.error('Error fetching appointments:', error);
        this.useSampleData();
      }
    },
    
    useSampleData() {
      this.appointments = [
        {
          "appointment_with": "Lead",
          "calendar_event": null,
          "custom_scheduled_end_time": "2025-10-04 14:23:51",
          "customer_details": "Something detail goes here",
          "customer_email": "lijsamuael@gmail.com",
          "customer_name": "Samuael Ketema",
          "customer_phone_number": "0921644607",
          "customer_skype": null,
          "docstatus": 0,
          "doctype": "Appointment",
          "modified": "2025-10-04 12:36:41.791884",
          "name": "APMT-Samuael Ketema-0003",
          "party": null,
          "scheduled_time": "2025-10-04 12:23:57",
          "status": "Unverified"
        },
        {
          "appointment_with": "Lead",
          "calendar_event": "EV00001",
          "custom_scheduled_end_time": "2025-10-04 16:59:51",
          "customer_details": "Something goes here like details of the appointment",
          "customer_email": "samict77@gmail.com",
          "customer_name": "Elsabet Meseret",
          "customer_phone_number": "0921644607",
          "customer_skype": null,
          "docstatus": 0,
          "doctype": "Appointment",
          "modified": "2025-10-04 12:38:35.136958",
          "name": "APMT-Elsabet Meseret-0004",
          "party": "CRM-LEAD-2025-00002",
          "scheduled_time": "2025-10-04 14:37:46",
          "status": "Open"
        }
      ];
      this.updateCalendarEvents();
    },
    
    updateCalendarEvents() {
      this.calendarOptions.events = this.appointments.map(appointment => ({
        id: appointment.name,
        title: `${appointment.customer_name} - ${this.formatTime(appointment.scheduled_time)}`,
        start: appointment.scheduled_time,
        end: appointment.custom_scheduled_end_time,
        extendedProps: {
          appointmentData: appointment
        },
        backgroundColor: this.getStatusColor(appointment.status),
        borderColor: this.getStatusColor(appointment.status),
        textColor: '#ffffff'
      }));
    },
    
    getStatusColor(status) {
      const colors = {
        'Open': '#8acc33',
        'Scheduled': '#3B82F6',
        'Unverified': '#F59E0B',
        'Cancelled': '#EF4444'
      };
      return colors[status] || '#6B7280';
    },
    
    statusBadgeClasses(status) {
      const statusClasses = {
        'Open': 'bg-green-100 text-green-800',
        'Scheduled': 'bg-blue-100 text-blue-800',
        'Unverified': 'bg-amber-100 text-amber-800',
        'Cancelled': 'bg-red-100 text-red-800'
      };
      return statusClasses[status] || 'bg-gray-100 text-gray-800';
    },
    
    getInitials(name) {
      return name.split(' ').map(n => n[0]).join('').toUpperCase().substring(0, 2);
    },
    
    calculateDuration(start, end) {
      const startTime = new Date(start);
      const endTime = new Date(end);
      const duration = endTime - startTime;
      const hours = Math.floor(duration / (1000 * 60 * 60));
      const minutes = Math.floor((duration % (1000 * 60 * 60)) / (1000 * 60));
      
      if (hours > 0) {
        return `${hours}h ${minutes}m`;
      }
      return `${minutes}m`;
    },
    
    formatDate(dateTimeString) {
      if (!dateTimeString) return '';
      const date = new Date(dateTimeString);
      return date.toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric'
      });
    },
    
    viewAppointmentDetails(appointment) {
      this.selectedAppointment = appointment;
    },
    
    editAppointmentFromList(appointment) {
      this.editAppointment(appointment);
    },
    
    async deleteAppointmentFromList(appointment) {
      await this.deleteAppointment(appointment);
    },
    
    handleEventClick(info) {
      this.selectedAppointment = info.event.extendedProps.appointmentData;
    },
    
    async handleEventDrop(info) {
      const appointment = info.event.extendedProps.appointmentData;
      
      const startTime = info.event.start;
      const endTime = info.event.end || info.event.start;
      
      try {
        await this.updateAppointmentInERP({
          ...appointment,
          scheduled_time: this.formatDateForAPI(startTime),
          custom_scheduled_end_time: this.formatDateForAPI(endTime)
        });
        
        await this.fetchAppointments();
      } catch (error) {
        console.error('Error updating appointment:', error);
        info.revert();
      }
    },
    
    async handleEventResize(info) {
      const appointment = info.event.extendedProps.appointmentData;
      
      const startTime = info.event.start;
      const endTime = info.event.end;
      
      try {
        await this.updateAppointmentInERP({
          ...appointment,
          scheduled_time: this.formatDateForAPI(startTime),
          custom_scheduled_end_time: this.formatDateForAPI(endTime)
        });
        
        await this.fetchAppointments();
      } catch (error) {
        console.error('Error resizing appointment:', error);
        info.revert();
      }
    },
    
    handleEventDidMount(info) {
      const appointment = info.event.extendedProps.appointmentData;
      const status = appointment.status;
      
      info.el.style.borderLeft = `4px solid ${this.getStatusColor(status)}`;
      info.el.style.borderRadius = '4px';
      
      info.el.setAttribute('title', this.getEventTooltip(appointment));
      
      info.el.addEventListener('mouseenter', () => {
        info.el.style.transform = 'scale(1.02)';
        info.el.style.zIndex = '1000';
        info.el.style.boxShadow = '0 4px 12px rgba(0, 0, 0, 0.1)';
      });
      
      info.el.addEventListener('mouseleave', () => {
        info.el.style.transform = 'scale(1)';
        info.el.style.zIndex = '';
        info.el.style.boxShadow = '';
      });
    },
    
    getEventTooltip(appointment) {
      return `${appointment.customer_name}\n${this.formatTime(appointment.scheduled_time)} - ${this.formatTime(appointment.custom_scheduled_end_time)}\nStatus: ${appointment.status}`;
    },
    
    handleDateSelect(selectInfo) {
      this.newAppointment.scheduled_time = this.formatDateForInput(selectInfo.start);
      this.newAppointment.custom_scheduled_end_time = this.formatDateForInput(selectInfo.end);
      this.showNewAppointmentModal = true;
      
      selectInfo.view.calendar.unselect();
    },
    
async createAppointment() {
  try {
    const formattedAppointment = {
      doctype: 'Appointment',
      ...this.newAppointment,
      scheduled_time: this.formatDateForAPI(this.newAppointment.scheduled_time),
      custom_scheduled_end_time: this.formatDateForAPI(this.newAppointment.custom_scheduled_end_time),
      custom_customer: this.newAppointment.custom_customer // Add this line
    };
    
    const response = await fetch('/api/method/frappe.client.insert', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Frappe-CSRF-Token': this.getCSRFToken()
      },
      body: JSON.stringify({
        doc: formattedAppointment
      })
    });
    
    if (response.ok) {
      const result = await response.json();
      this.appointments.push(result.message);
      this.updateCalendarEvents();
      this.showNewAppointmentModal = false;
      this.resetNewAppointmentForm();
    } else {
      console.error('Failed to create appointment');
      alert('Failed to create appointment. Please try again.');
    }
  } catch (error) {
    console.error('Error creating appointment:', error);
    alert('Error creating appointment. Please try again.');
  }
},
    
    async updateAppointment() {
      try {
        const formattedAppointment = {
          doctype: 'Appointment',
          ...this.editingAppointment,
          scheduled_time: this.formatDateForAPI(this.editingAppointment.scheduled_time),
          custom_scheduled_end_time: this.formatDateForAPI(this.editingAppointment.custom_scheduled_end_time)
        };
        
        await this.updateAppointmentInERP(formattedAppointment);
        this.editingAppointment = null;
        await this.fetchAppointments();
      } catch (error) {
        console.error('Error updating appointment:', error);
        alert('Error updating appointment. Please try again.');
      }
    },
    
    async updateAppointmentInERP(appointmentData) {
      const response = await fetch('/api/method/frappe.client.set_value', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': this.getCSRFToken()
        },
        body: JSON.stringify({
          doctype: 'Appointment',
          name: appointmentData.name,
          fieldname: appointmentData
        })
      });
      
      if (!response.ok) {
        throw new Error('Failed to update appointment in ERP');
      }
      
      return await response.json();
    },
    
    async deleteAppointment(appointment) {
      if (confirm(`Are you sure you want to delete the appointment with ${appointment.customer_name}?`)) {
        try {
          const response = await fetch('/api/method/frappe.client.delete', {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              'X-Frappe-CSRF-Token': this.getCSRFToken()
            },
            body: JSON.stringify({
              doctype: 'Appointment',
              name: appointment.name
            })
          });
          
          if (response.ok) {
            this.appointments = this.appointments.filter(a => a.name !== appointment.name);
            this.updateCalendarEvents();
            this.selectedAppointment = null;
          } else {
            console.error('Failed to delete appointment');
            alert('Failed to delete appointment. Please try again.');
          }
        } catch (error) {
          console.error('Error deleting appointment:', error);
          alert('Error deleting appointment. Please try again.');
        }
      }
    },
    
    editAppointment(appointment) {
      this.editingAppointment = { ...appointment };
      this.editingAppointment.scheduled_time = this.formatDateForInput(appointment.scheduled_time);
      this.editingAppointment.custom_scheduled_end_time = this.formatDateForInput(appointment.custom_scheduled_end_time);
      this.selectedAppointment = null;
    },
    
resetNewAppointmentForm() {
  this.newAppointment = {
    customer_name: '',
    customer_email: '',
    customer_phone_number: '',
    customer_details: '',
    scheduled_time: '',
    custom_scheduled_end_time: '',
    appointment_with: 'Lead',
    status: 'Open',
    custom_customer: '' // Add this line
  };
  this.selectedCustomer = null; // Add this line
},
    
    formatDateForAPI(dateTime) {
      if (!dateTime) return '';
      
      const date = dateTime instanceof Date ? dateTime : new Date(dateTime);
      
      const year = date.getFullYear();
      const month = String(date.getMonth() + 1).padStart(2, '0');
      const day = String(date.getDate()).padStart(2, '0');
      const hours = String(date.getHours()).padStart(2, '0');
      const minutes = String(date.getMinutes()).padStart(2, '0');
      
      return `${year}-${month}-${day} ${hours}:${minutes}:00`;
    },
    
    formatDateForInput(dateTimeString) {
      if (!dateTimeString) return '';
      const date = new Date(dateTimeString);
      const year = date.getFullYear();
      const month = String(date.getMonth() + 1).padStart(2, '0');
      const day = String(date.getDate()).padStart(2, '0');
      const hours = String(date.getHours()).padStart(2, '0');
      const minutes = String(date.getMinutes()).padStart(2, '0');
      return `${year}-${month}-${day}T${hours}:${minutes}`;
    },
    
    formatDateTime(dateTimeString) {
      if (!dateTimeString) return '';
      const date = new Date(dateTimeString);
      return date.toLocaleString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    },
    
    formatTime(dateTimeString) {
      if (!dateTimeString) return '';
      const date = new Date(dateTimeString);
      return date.toLocaleTimeString('en-US', {
        hour: '2-digit',
        minute: '2-digit',
        hour12: true
      });
    },
    
    getCSRFToken() {
      const metaTag = document.querySelector('meta[name="csrf-token"]');
      return metaTag ? metaTag.getAttribute('content') : '';
    }
  }
}
</script>

<style>
/* Custom FullCalendar styles to match the light theme */
.fc {
  font-family: 'Inter', sans-serif;
}

.fc-header-toolbar {
  padding: 1.5rem 1.5rem 0.5rem 1.5rem;
  margin-bottom: 0 !important;
  background-color: #ffffff !important;
}

.fc-toolbar-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #1f2937 !important;
}

.fc-button {
  background-color: #ffffff !important;
  border: 1px solid #8acc33 !important;
  color: #8acc33 !important;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  transition: all 0.2s;
}

.fc-button:hover {
  background-color: #f3f4f6 !important;
  border-color: #8acc33 !important;
}

.fc-button-primary:not(:disabled).fc-button-active {
  background-color: #8acc33 !important;
  border-color: #8acc33 !important;
  color: #ffffff !important;
}

.fc-daygrid-day-number {
  font-weight: 500;
  color: #1f2937 !important;
  padding: 0.5rem;
}

.fc-day-today {
  background-color: #f3f4f6 !important;
}

.fc-day-today .fc-daygrid-day-number {
  color: #8acc33 !important;
  font-weight: 600;
}

.fc-event {
  border: none;
  border-radius: 0.375rem;
  padding: 0.25rem 0.5rem;
  font-size: 0.75rem;
  cursor: pointer;
  font-weight: 500;
  margin: 1px 2px;
  transition: all 0.2s ease-in-out;
  position: relative;
}

.fc-event-title {
  font-weight: 500;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: #ffffff !important;
}

.fc-col-header-cell {
  background-color: #f3f4f6 !important;
  font-weight: 600;
  color: #1f2937 !important;
  padding: 0.75rem 0;
  border-right: 1px solid #e5e7eb !important;
  border-bottom: 1px solid #e5e7eb !important;
}

.fc-col-header-cell:last-child {
  border-right: none !important;
}

.fc-daygrid-day-frame {
  min-height: 120px;
  border-right: 1px solid #e5e7eb !important;
  border-bottom: 1px solid #e5e7eb !important;
}

.fc-daygrid-day:last-child .fc-daygrid-day-frame {
  border-right: none !important;
}

.fc-scrollgrid {
  border: 1px solid #e5e7eb !important;
}

.fc-theme-standard td, .fc-theme-standard th {
  border: 1px solid #e5e7eb !important;
}

.fc-day-other {
  background-color: #f9fafb !important;
}

.fc-day-other .fc-daygrid-day-number {
  color: #6b7280 !important;
}

/* TimeGrid views (Week and Day) */
.fc-timegrid-slot {
  border-bottom: 1px solid #e5e7eb !important;
}

.fc-timegrid-now-indicator-line {
  border-color: #8acc33 !important;
}

.fc-timegrid-now-indicator-arrow {
  border-color: #8acc33 !important;
}

/* Selection highlight */
.fc-highlight {
  background: rgba(138, 204, 51, 0.1) !important;
  border: 1px dashed #8acc33 !important;
}

/* Tooltip styles */
.fc-event[title]:hover:after {
  content: attr(title);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: #ffffff;
  color: #1f2937;
  padding: 0.5rem;
  border-radius: 0.375rem;
  font-size: 0.75rem;
  white-space: pre-line;
  z-index: 1000;
  min-width: 200px;
  text-align: center;
  border: 1px solid #e5e7eb;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

/* Ensure events are visible in all views */
.fc-daygrid-event {
  margin: 1px 2px;
}

.fc-timegrid-event {
  margin: 1px;
  border-radius: 0.375rem;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .fc-toolbar {
    flex-direction: column;
    gap: 1rem;
  }
  
  .fc-toolbar-chunk {
    display: flex;
    justify-content: center;
  }
  
  .fc-event-resizer {
    opacity: 1;
  }
}
</style>