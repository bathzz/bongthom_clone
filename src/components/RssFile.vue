<script setup>
import rssFile from "@/data/rss_file.json";
</script>

<template>
  <tbody>
    <tr v-for="item in rssFile">
      <td v-if="item.img" class="sidebar-background sidebar-rss">
        <a href="#">
          <img :src="item.img" alt="rss" />
          {{ item.text }}
        </a>
      </td>

      <td v-else style="text-align: center; padding: 0 0 20px 0">
        <div style="background-color: #faeef6">
          <a href="#" style="font-size: 12px; color: black; font-weight: bold">
            <span
              style="
                text-decoration: underline;
                color: #003399;
                font-weight: 900;
              "
            >
              {{ item.text }}
            </span>

            {{ item.subText }}

            <br />
          </a>
        </div>
      </td>
    </tr>
  </tbody>
</template>
