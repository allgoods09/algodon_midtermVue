<template>
  <div class="container-fluid mt-1 pt-1">
  <div class="row gx-5 justify-content-center">
      <!-- Registration Form -->
  <div class="col-lg-5 col-md-6 col-12 mb-4">
        <h2>Student Registration</h2>
        <form @submit.prevent="handleSubmit" novalidate>
          <div class="mb-3">
            <label for="name" class="form-label">Name</label>
            <input
              type="text"
              class="form-control"
              id="name"
              v-model="name"
              :class="{'is-invalid': nameError}"
              required
            >
            <div class="invalid-feedback" v-if="nameError">
              {{ nameError }}
            </div>
          </div>
          <div class="mb-3">
            <label for="email" class="form-label">Email</label>
            <input
              type="email"
              class="form-control"
              id="email"
              v-model="email"
              :class="{'is-invalid': emailError}"
              required
            >
            <div class="invalid-feedback" v-if="emailError">
              {{ emailError }}
            </div>
          </div>
          <div class="mb-3">
            <label for="studentId" class="form-label">Student ID</label>
            <input
              type="text"
              class="form-control"
              id="studentId"
              v-model="studentId"
            >
          </div>
          <button type="submit" class="btn btn-primary">Register</button>
          <button class="btn btn-secondary mb-2 mt-2 pt-2" @click="fetchStudents">Fetch Students</button>
        </form>
        <div v-if="submitted" class="alert alert-success mt-3">
          Registration successful!
        </div>
      </div>

      <!-- Search Form -->
  <div class="col-lg-5 col-md-6 col-12 mb-4">
        <h3>Search Student by ID or Name</h3>
        <form class="row g-3 mb-3" @submit.prevent="searchStudent">
          <div class="col-auto">
            <input type="text" class="form-control" placeholder="Enter ID or Name" v-model="searchQuery">
          </div>
          <div class="col-auto">
            <button type="submit" class="btn btn-info">Search</button>
          </div>
        </form>
        <div v-if="searchLoading" class="text-info">Searching...</div>
        <div v-if="searchError" class="alert alert-danger">{{ searchError }}</div>
        <div v-if="searchResult" class="card mb-3">
          <div class="card-body">
            <h5 class="card-title">{{ searchResult.name }}</h5>
            <h6 class="card-subtitle mb-2 text-muted">{{ searchResult.email }}</h6>
            <p class="card-text">Username: {{ searchResult.username }}</p>
          </div>
        </div>
        <div v-else-if="searchNoResult" class="alert alert-warning">No result found.</div>
      </div>
    </div>

    <!-- Fetched Students List -->
    <div class="mt-5">
      <div v-if="loading" class="text-info">Loading students...</div>
      <div v-if="fetchError" class="alert alert-danger">{{ fetchError }}</div>
      <div class="row">
        <div v-for="student in students" :key="student.id" class="col-md-4 mb-3">
          <div class="card">
            <div class="card-body">
              <h5 class="card-title">{{ student.name }}</h5>
              <h6 class="card-subtitle mb-2 text-muted">{{ student.email }}</h6>
              <p class="card-text">Username: {{ student.username }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>

import { ref } from 'vue';

export default {
  name: 'StudentRegistration',
  setup() {
    const name = ref('');
    const email = ref('');
    const studentId = ref('');
    const nameError = ref('');
    const emailError = ref('');
    const submitted = ref(false);

  // For fetching students
  const students = ref([]);
  const loading = ref(false);
  const fetchError = ref('');

  // For searching student
  const searchQuery = ref('');
  const searchResult = ref(null);
  const searchError = ref('');
  const searchLoading = ref(false);
  const searchNoResult = ref(false);

    const validate = () => {
      let valid = true;
      nameError.value = '';
      emailError.value = '';
      submitted.value = false;

      if (!name.value) {
        nameError.value = 'Name is required.';
        valid = false;
      } else if (name.value.length < 3) {
        nameError.value = 'Name must be at least 3 characters.';
        valid = false;
      }

      if (!email.value) {
        emailError.value = 'Email is required.';
        valid = false;
      } else if (!/^\S+@\S+\.\S+$/.test(email.value)) {
        emailError.value = 'Please enter a valid email address.';
        valid = false;
      }

      return valid;
    };

    const handleSubmit = () => {
      if (validate()) {
        submitted.value = true;
        // Reset form or send data to server here
      }
    };

    // Fetch students from JSONPlaceholder
    const fetchStudents = async () => {
      loading.value = true;
      fetchError.value = '';
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        if (!response.ok) throw new Error('Failed to fetch students');
        students.value = await response.json();
      } catch (err) {
        fetchError.value = err.message;
      } finally {
        loading.value = false;
      }
    };

    // Search student by ID or name
    const searchStudent = async () => {
      searchResult.value = null;
      searchError.value = '';
      searchNoResult.value = false;
      if (!searchQuery.value) {
        searchError.value = 'Please enter an ID or name to search.';
        return;
      }
      searchLoading.value = true;
      try {
        // Try to search by ID first
        let url = `https://jsonplaceholder.typicode.com/users/${searchQuery.value}`;
        let response = await fetch(url);
        if (response.ok) {
          const data = await response.json();
          // If found by ID (object with id)
          if (data && data.id) {
            searchResult.value = data;
            return;
          }
        }
        // If not found by ID, search by name
        url = `https://jsonplaceholder.typicode.com/users`;
        response = await fetch(url);
        if (!response.ok) throw new Error('Failed to fetch students');
        const allStudents = await response.json();
        const found = allStudents.find(s => s.name.toLowerCase() === searchQuery.value.toLowerCase());
        if (found) {
          searchResult.value = found;
        } else {
          searchNoResult.value = true;
        }
      } catch (err) {
        searchError.value = err.message;
      } finally {
        searchLoading.value = false;
      }
    };

    return {
      name,
      email,
      studentId,
      nameError,
      emailError,
      submitted,
      handleSubmit,
      // For fetching students
      students,
      loading,
      fetchError,
      fetchStudents,
      // For searching
      searchQuery,
      searchResult,
      searchError,
      searchLoading,
      searchNoResult,
      searchStudent
    };
  }
};
</script>
