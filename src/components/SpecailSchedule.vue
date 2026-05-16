<script setup>
  import specailSchedule from "@/data/special_schedule.json";
</script>

<template>
  <tbody>
    <tr v-for="item in specailSchedule">
      <td class="sidebar-background">
        <a href="#">» {{ item.text }}</a>
      </td>
    </tr>
  </tbody>
</template>
