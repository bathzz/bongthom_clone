<script setup>
  import menuNavbar from "@/data/menu_navbar.json"
</script>
<template>
  <table class="navbar">
    <tr>
      <!-- Login -->
      <td class="navbar-login">
        <table style="width: 100%;">
          <tr>
            <td>
              <a href="#" style="font-size: 10px">
                <img
                  src="../assets/images/secure.gif"
                  alt="logo secure"
                  style="vertical-align: middle; margin-right: 5px"
                />
                Member Login
              </a>
            </td>
          </tr>

          <tr>
            <td>
              <a href="#" style="font-size: 10px">
                <img
                  src="../assets/images/secure.gif"
                  alt="logo secure"
                  style="vertical-align: middle; margin-right: 5px"
                />
                Sign Up
              </a>
            </td>
          </tr>

          <tr>
            <td>
              <a href="#" style="font-size: 10px">
                <img
                  src="../assets/images/secure.gif"
                  alt="logo secure"
                  style="vertical-align: middle; margin-right: 5px"
                />
                Employee Login
              </a>
            </td>
          </tr>
        </table>
      </td>
      <!-- //Login -->

      <td v-for="item in menuNavbar" style="width: 20%; background-color: #faeef6;">
        
        <div style="display: flex; justify-content: center; text-align: center">
          <img :src="item.img" :alt="item.alt" />
          <a
            href="#"
            style="
              padding-left: 5px;
              text-decoration: none;
              color: black;
              font-size: 14px;
            "
            >{{item.title}} <br>{{item.text}}</a
          >
        </div>
        
      </td>
      
    </tr>
  </table>
</template>
