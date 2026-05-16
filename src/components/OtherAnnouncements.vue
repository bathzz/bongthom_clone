<script setup>
import announcements from "@/data/other_announcements.json";
</script>

<template>
  <tbody>
    <tr v-for="(item, index) in announcements" :key="index">
      <td class="sidebar-background">
        <a href="#" :style="{ color: item.color || null }">
          » {{ item.text }}
        </a>
      </td>
    </tr>
  </tbody>
</template>
