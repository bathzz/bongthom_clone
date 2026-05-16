<script setup>
  import quickClassifieds from "@/data/quick_classifieds.json"
</script>

<template>
  <td class="col-classifieds">
    <table style="width: 100%; background-color: rgb(243, 233, 250)">
      <tr>
        <td class="col-header">
          <span class="col-header-title">Quick View Latest Classifieds</span>
        </td>
      </tr>

      <tr>
        <td class="search-bar">
          <span class="col-header-text">Search Classifieds Title</span>
          <input type="text" class="search-bar-input" />
          <button class="search-bar-btn">&gt;</button>
        </td>
      </tr>

      <!-- Quick View Latest Classifieds -->
      <tbody>
        <tr v-for="item in quickClassifieds" class="classified-row">
          <td>
            <span class="job-row-dot">&#9679;</span>
            <a href="#" class="classified-row-title"
            >{{ item.title }}</a
            ><br><span class="classified-row-category"
            >{{ item.category }}</span
            >
          </td>
        </tr>
      </tbody>
      <!-- //Quick View Latest Classifieds -->

      <tr>
        <td class="classified-footer">
          <a href="#">Quick View all classified ads</a>
        </td>
      </tr>
      <!-- //Classified rows -->
    </table>
  </td>
</template>
