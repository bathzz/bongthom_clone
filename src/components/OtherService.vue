<script setup>
import service from "@/data/service.json"
</script>

<template>
  <tbody>
    <tr v-for="item in service">
      <td class="sidebar-background">
        <a href="#">
          » {{ item.text }} <br />
          <span style="padding-left: 10px"> {{ item.subText }} </span>
        </a>
      </td>
    </tr>
  </tbody>
</template>
