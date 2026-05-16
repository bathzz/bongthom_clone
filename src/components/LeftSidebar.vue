<script setup>
import Announcements from './OtherAnnouncements.vue';
import Organization from './Organization.vue';
import OtherService from './OtherService.vue';
import QuickLink from './QuickLink.vue';
import RssFile from './RssFile.vue';
import SpecailSchedule from './SpecailSchedule.vue';
import OtherAnnouncements from './OtherAnnouncements.vue';
</script>

<template>
  <td class="sidebar">
    <table>
      <tr>
        <td><img src="../assets/images/secure.gif" alt="secure" /></td>
      </tr>

      <!-- Quick Links -->
      <tr>
        <td class="sidebar-header-blue"><p>Quick Links</p></td>
      </tr>
      <tr>
        <td class="quick-link">
          <span style="font-size: 12px">BongThom-ID:</span>
          <input type="text" class="quick-input" />
          <button class="quick-btn">&gt;</button>
        </td>
      </tr>
  
        <QuickLink/>

      <!-- //Quick Links -->

      <tr>
        <td style="display: flex; background-color: #faeef6">
          <img
            src="../assets/images/facebook.jpg"
            alt="Facebook"
            width="30"
            height="30"
          />
          <a
            href="#"
            style="
              font-size: 11px;
              text-align: center;
              color: #0351ef;
              font-weight: bold;
            "
            >See the Bong Thom dot Com Jobs on Facebook</a
          >
        </td>
      </tr>

      <!-- Job Quick Lists -->
      <tr>
        <td style="padding-top: 5px; padding-bottom: 5px">
          <p
            style="
              background-color: #d5dff2;
              font-weight: bold;
              color: rgb(157, 8, 8);
              text-align: center;
            "
          >
            Job Quick Lists
          </p>
        </td>
      </tr>

      <!-- Special Schedule -->
      <tr>
        <td class="sidebar-sub-title">
          <p>Special Schedule</p>
        </td>
      </tr>

      <SpecailSchedule/>
      <!-- //Special Schedule -->

      <!-- Organization Type -->
      <tr>
        <td class="sidebar-sub-title">
          <p>Organization Type</p>
        </td>
      </tr>

      <Organization/>
      <!-- //Organization Type -->

      <tr>
        <td class="sidebar-sub-title">
          <p>Other Announcements</p>
        </td>
      </tr>
      <!-- Other Announcements -->
      <OtherAnnouncements/>
      <!-- //Other Announcements -->

      <!-- //Job Quick Lists -->

      <!-- Other Services -->
      <tr>
        <td style="padding: 15px 0 0 0">
          <p
            style="
              background-color: #d5dff2;
              font-weight: bold;
              color: rgb(157, 8, 8);
              text-align: center;
            "
          >
            Other Services
          </p>
        </td>
      </tr>
      <OtherService/>
      <!-- //Other Services -->

      <!-- RSS Files -->
      <tr>
        <td style="padding: 20px 0 0 0">
          <p
            style="
              text-align: center;
              font-weight: bold;
              font-size: 10px;
              color: #003399;
              background-color: #d5dff2;
            "
          >
            RSS Files
          </p>
        </td>
      </tr>
      <RssFile/>
      <tr>
        <td class="sidebar-note sidebar-background">
          <p>
            * NOTE: The numbers in brackets above () are the number of
            announcements containing job positions in that category
          </p>
        </td>
      </tr>
      <!-- //RSS Files -->
    </table>
  </td>
</template>
