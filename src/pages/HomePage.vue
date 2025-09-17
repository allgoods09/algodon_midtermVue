<template>
  <div class="container mt-5 pt-5">
    <StudentRegistration />
  </div>
</template>

<script>
import StudentRegistration from '../components/StudentRegistration.vue';
export default {
  name: 'HomePage',
  components: { StudentRegistration }
};
</script>
