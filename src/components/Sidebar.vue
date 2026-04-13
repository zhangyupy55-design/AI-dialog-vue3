<template>
  <el-aside :width="isCollapse ? '64px' : '264px'">
     <el-menu
        :collapse="isCollapse"
        :collapse-transition="false"
        default-active="2"
        class="menu-style"
      >
        <div class="brand">
          <el-image class="brand-image" :src="iconUrl" alt="logo" />
          <div class="info-card" v-show="!isCollapse">
            <h1 class="brand-title">心理健康AI助手</h1>
            <p class="sub-title">管理后台</p>
          </div>
        </div>
        <el-menu-item @click="selectMenu" v-for="item in router.options.routes[0].children" :key="item.path" :index="item.path">
          <!-- 动态插入element-plus的图标组件 -->
          <el-icon><component :is="item.meta.icon" /></el-icon>
          <span>{{ item.meta.title }}</span>
        </el-menu-item>
      </el-menu>
  </el-aside>
</template>

<script setup>
import { useAdminStore } from '@/stores/admin'
import { computed } from 'vue'

// 定义计算属性，根据 isCollapse 状态动态切换菜单宽度
const isCollapse = computed(() => useAdminStore().isCollapse)



// 导入路由和使用路由
import { useRouter } from 'vue-router'
const router = useRouter()
// 将图标相对路径转化为绝对路径
const iconUrl = new URL('/src/assets/images/机器人.png', import.meta.url).href

const selectMenu = (key) => {
  const currentRoute = router.options.routes[0]  
  // 跳转对应的路由
  router.push(`${currentRoute.path}/${key.index}`)
}






</script>

<style lang="scss" scoped>
.menu-style {
  height: 100%;
}
.brand {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 12px;
  background-color: #ffffff;
  border-bottom: 1px solid #e4e7ed;
  .info-card {
    .brand-title {
      font-size: 20px;
      font-weight: bold;
      margin-bottom: 5px;
      color: #1f2937;
    }
    .sub-title {
      font-size: 14px;
      color: #6b7280;
    }
  }
}
.brand-image {
  height: 50px;
  width: 50px;
  margin-right: 10px;
}

</style>
