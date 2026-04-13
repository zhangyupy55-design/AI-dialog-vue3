<template>
  <div class="backend-layout">
    <el-container class="main-container">
        <Sidebar />
    <el-container>
        <el-header>
          <Navbar />
        </el-header>       
        <el-main class="main-content">
          <router-view class="content-container"></router-view>
        </el-main>
    </el-container>
    </el-container>
  </div>
</template>

<script setup>
import Sidebar from '@/components/Sidebar.vue'
import Navbar from '@/components/Navbar.vue'
</script>



<style lang="scss" scoped>
.backend-layout {
  height: 100vh;
  .el-header {
    height: 74px !important;
  }
  .main-container {
    height: 100%;
  }
    .content-container {
      min-height: calc(100vh - 74px);
      padding: 20px;
      background-color: #fff;
  }
}


</style>
