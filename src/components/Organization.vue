<script setup>
import organization from "@/data/organization_type.json"
</script>

<template>
  <tbody>
    <tr v-for="item in organization">
      <td class="sidebar-background">
        <a href="#">» {{ item.text }}</a>
      </td>
    </tr>
  </tbody>
</template>
