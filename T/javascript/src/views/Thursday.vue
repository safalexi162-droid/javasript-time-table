<template>
  <div>
    <Navbar />

    <h1>Thursday Timetable</h1>

    <table>
      <thead>
        <tr>
          <th>Time</th>
          <th>Course</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <td>8:00 - 10:00</td>
          <td>Mathematics</td>
        </tr>

        <tr>
          <td>10:00 - 12:00</td>
          <td>Web Development</td>
        </tr>

        <tr>
          <td>1:00 - 3:00</td>
          <td>Database</td>
        </tr>
      </tbody>
    </table>

    <Activities />
  </div>
</template>

<script setup>
import Navbar from '../components/Navbar.vue'
import Activities from '../components/Activities.vue'
</script>

<style scoped>
h1 {
  text-align: center;
  margin: 20px;
  color: #2563eb;
}

table {
  width: 80%;
  margin: auto;
  border-collapse: collapse;
}

th,
td {
  border: 1px solid #ccc;
  padding: 15px;
  text-align: center;
}

th {
  background-color: #2563eb;
  color: white;
}
</style>