<script setup>
import quickLinks from "@/data/quick_link.json";
</script>

<template>
  <tbody>
    <tr v-for="item in quickLinks">
      <td class="sidebar-background sidebar-text-bold">
        <a href="#">
          » {{ item.text }}
          <span v-if="item.new" style="color: red">
            {{ item.new }}
          </span>
          <img v-if="item.icon" :src="item.icon" width="16" />
        </a>
      </td>
    </tr>
  </tbody>
</template>
