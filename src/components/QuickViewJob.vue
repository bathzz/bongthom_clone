<script setup>
import quickView from "@/data/quick_view.json"
</script>
<template>
  <td class="col-jobs">
    <table style="width: 100%; background-color: rgb(233, 245, 253)">
      <tr>
        <td class="col-header">
          <span class="col-header-title">Quick View Latest Jobs</span>
          <span class="col-header-text"
            >( <img src="../assets/images/new.gif" alt="new" /> = New)</span
          >
        </td>
      </tr>

      <tr>
        <td class="search-bar">
          <span class="search-bar-text">Search Job Title</span>
          <input type="text" class="search-bar-input" />
          <button class="search-bar-btn">&gt;</button>
        </td>
      </tr>

      <!-- Quick View Latest Jobs -->
      <tbody>
         <tr v-for="item in quickView" class="job-row">
          <td>
            <span class="job-row-dot">&#9679;</span>
            <img :src="item.img" alt="new">
            <a href="#" class="job-row-title-thin">{{ item.text }}</a
            ><br>
            <span class="job-row-company-thin"
              >{{ item.company }}</span
            >
            <img :src="item.img_arrow" alt="details">
          </td>
      </tr>
      </tbody>
      <!-- //Quick View Latest Jobs -->

      <tr>
        <td class="classified-footer">
          <a href="#">Quick View all classified ads</a>
        </td>
      </tr>
      <!-- //Job rows -->
    </table>
  </td>
</template>
