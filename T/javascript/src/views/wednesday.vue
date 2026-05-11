<template>
  <div class="page">

    <h1>Wednesday Activities</h1>

    <table>
      <tr>
        <th>Time</th>
        <th>Activity</th>
      </tr>

      <tr>
        <td>6:00 AM - 7:00 AM</td>
        <td>Morning Exercise</td>
      </tr>

      <tr>
        <td>8:00 AM - 10:00 AM</td>
        <td>Attend Classes</td>
      </tr>

      <tr>
        <td>10:00 AM - 12:00 PM</td>
        <td>Coding Practice</td>
      </tr>

      <tr>
        <td>1:00 PM - 2:00 PM</td>
        <td>Reading Notes</td>
      </tr>

      <tr>
        <td>3:00 PM - 5:00 PM</td>
        <td>Listening to Music</td>
      </tr>

      <tr>
        <td>6:00 PM - 8:00 PM</td>
        <td>Watching Football</td>
      </tr>

      <tr>
        <td>8:00 PM - 9:00 PM</td>
        <td>Gaming</td>
      </tr>
    </table>

  </div>
</template>

<style scoped>
.page {
  text-align: center;
  padding: 30px;
}

h1 {
  color: #2563eb;
  margin-bottom: 20px;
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
}

th {
  background-color: #2563eb;
  color: white;
}

tr:nth-child(even) {
  background-color: #f1f5f9;
}
</style>