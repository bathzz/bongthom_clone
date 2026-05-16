<script setup>
import SiteHeader from "./components/SiteHeader.vue";
import KhmerBar from "./components/KhmerBar.vue";
import Navbar from "./components/Navbar.vue";
import LeftSidebar from "./components/LeftSidebar.vue";
import QuickViewJob from "./components/QuickViewJob.vue";
import QuickViewClassifieds from "./components/QuickViewClassifieds.vue";
import SiteFooter from "./components/SiteFooter.vue";
</script>

<template>
  <SiteHeader />
  <div class="page-wrapper">
    <KhmerBar />
    <Navbar />
    <table style="width: 100%">
      <tr>
        <LeftSidebar/>
        <QuickViewJob/>
        <QuickViewClassifieds/>
      </tr>
    </table>
  </div>
  <SiteFooter/>
</template>

