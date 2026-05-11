<template>
  <div class="app">

    <!-- NAVBAR -->
    <nav class="navbar">
      <button @click="currentDay = 'home'">Home</button>
      <button @click="currentDay = 'monday'">Monday</button>
      <button @click="currentDay = 'tuesday'">Tuesday</button>
      <button @click="currentDay = 'wednesday'">Wednesday</button>
      <button @click="currentDay = 'thursday'">Thursday</button>
      <button @click="currentDay = 'friday'">Friday</button>
    </nav>

    <!-- HOME -->
    <div v-if="currentDay === 'home'" class="home">
      <h1>OUR CLASS TIMETABLE</h1>

      <div class="activities">
        <h2>Daily Activities</h2>

        <ul>
          <li>Read Notes</li>
          <li>Attend Classes</li>
          <li>Do Assignments</li>
          <li>Practice Coding</li>
          <li>Group Discussion</li>
        </ul>
      </div>
    </div>

    <!-- MONDAY -->
    <div v-if="currentDay === 'monday'">
      <h1>Monday Timetable</h1>

      <table>
        <tr>
          <th>Time</th>
          <th>Course</th>
        </tr>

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
      </table>

      <div class="activities">
        <h2>Monday Activities</h2>

        <ul>
          <li>Finish math exercises</li>
          <li>Practice HTML and CSS</li>
          <li>Read database notes</li>
        </ul>
      </div>
    </div>

    <!-- TUESDAY -->
    <div v-if="currentDay === 'tuesday'">
      <h1>Tuesday Timetable</h1>

      <table>
        <tr>
          <th>Time</th>
          <th>Course</th>
        </tr>

        <tr>
          <td>8:00 - 10:00</td>
          <td>Networking</td>
        </tr>

        <tr>
          <td>10:00 - 12:00</td>
          <td>Java Programming</td>
        </tr>

        <tr>
          <td>1:00 - 3:00</td>
          <td>Operating Systems</td>
        </tr>
      </table>

      <div class="activities">
        <h2>Tuesday Activities</h2>

        <ul>
          <li>Practice Java coding</li>
          <li>Study networking devices</li>
          <li>Complete operating systems assignment</li>
        </ul>
      </div>
    </div>

    <!-- WEDNESDAY -->
    <div v-if="currentDay === 'wednesday'">
      <h1>Wednesday Timetable</h1>

      <table>
        <tr>
          <th>Time</th>
          <th>Course</th>
        </tr>

        <tr>
          <td>8:00 - 10:00</td>
          <td>Physics</td>
        </tr>

        <tr>
          <td>10:00 - 12:00</td>
          <td>Chemistry</td>
        </tr>

        <tr>
          <td>1:00 - 3:00</td>
          <td>Biology</td>
        </tr>
      </table>

      <div class="activities">
        <h2>Wednesday Activities</h2>

        <ul>
          <li>Do physics calculations</li>
          <li>Study chemistry formulas</li>
          <li>Draw biology diagrams</li>
        </ul>
      </div>
    </div>

    <!-- THURSDAY -->
    <div v-if="currentDay === 'thursday'">
      <h1>Thursday Timetable</h1>

      <table>
        <tr>
          <th>Time</th>
          <th>Course</th>
        </tr>

        <tr>
          <td>8:00 - 10:00</td>
          <td>English</td>
        </tr>

        <tr>
          <td>10:00 - 12:00</td>
          <td>French</td>
        </tr>

        <tr>
          <td>1:00 - 3:00</td>
          <td>History</td>
        </tr>
      </table>

      <div class="activities">
        <h2>Thursday Activities</h2>

        <ul>
          <li>Write English essay</li>
          <li>Practice French speaking</li>
          <li>Read history chapters</li>
        </ul>
      </div>
    </div>

    <!-- FRIDAY -->
    <div v-if="currentDay === 'friday'">
      <h1>Friday Timetable</h1>

      <table>
        <tr>
          <th>Time</th>
          <th>Course</th>
        </tr>

        <tr>
          <td>8:00 - 10:00</td>
          <td>Entrepreneurship</td>
        </tr>

        <tr>
          <td>10:00 - 12:00</td>
          <td>Graphic Design</td>
        </tr>

        <tr>
          <td>1:00 - 3:00</td>
          <td>Project Work</td>
        </tr>
      </table>

      <div class="activities">
        <h2>Friday Activities</h2>

        <ul>
          <li>Prepare business ideas</li>
          <li>Create poster designs</li>
          <li>Complete group project</li>
        </ul>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const currentDay = ref('home')
</script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
}

.app {
  text-align: center;
}

.navbar {
  background-color: #2563eb;
  padding: 20px;
  display: flex;
  justify-content: center;
  gap: 15px;
}

.navbar button {
  background-color: white;
  color: #2563eb;
  border: none;
  padding: 10px 20px;
  font-weight: bold;
  cursor: pointer;
  border-radius: 5px;
}

.navbar button:hover {
  background-color: yellow;
}

table {
  width: 80%;
  margin: 20px auto;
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

.activities {
  width: 60%;
  margin: 30px auto;
  background-color: #f1f5f9;
  padding: 20px;
  border-radius: 10px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  padding: 8px;
}
</style>