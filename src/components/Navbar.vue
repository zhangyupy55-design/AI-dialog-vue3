<template>
  <div class = 'navbar'>
    <div class="flex-box">
      <el-button @click="handleCollapse">
        <el-icon><Expand /></el-icon>
      </el-button>
      <p class='page-title'>{{ route.meta.title }}</p>
    </div>
    <div class="flex-box">
      <!-- el-dropdown 下拉菜单组件，@command 事件在选择下拉项时触发 -->
      <el-dropdown @command="handleCommand">
        <!-- 下拉菜单的触发区域，点击这里展开下拉菜单 -->
        <div class="flex-box">
          <!-- 用户头像 -->
          <el-avatar src="https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png" size="medium" />
          <!-- 用户名 -->
          <p class="user-name">admin</p>
          <!-- 下拉箭头图标 -->
          <el-icon><ArrowDown /></el-icon>
        </div>
        <!-- #dropdown 插槽，用于定义下拉菜单的内容 -->
        <template #dropdown>
          <!-- 下拉菜单容器 -->
          <el-dropdown-menu>
            <!-- 下拉菜单项，command="logout" 表示该项被选中时传递 'logout' 参数 -->
            <el-dropdown-item command="logout">退出登录</el-dropdown-item>
          </el-dropdown-menu>
        </template>
      </el-dropdown>
    </div>

  </div>
</template>

<script setup>
import { useAdminStore } from '@/stores/admin'
import { ref } from 'vue'
import { useRouter,useRoute } from 'vue-router'
import {ElMessageBox} from 'element-plus'
import { logout } from '@/api/admin'

const router = useRouter()
const route = useRoute()


// 处理下拉菜单选择事件的函数
// command 参数是 el-dropdown-item 的 command 属性值
const handleCommand = (command) => {
  // 判断用户选择了哪个菜单项
  if (command === 'logout') {
    // 退出登录逻辑
    ElMessageBox.confirm('确定退出登录吗？', '提示', {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning'
    }).then(() =>{
      logout().then(() => {
        localStorage.removeItem('token')
        localStorage.removeItem('userInfo')
        router.push('/auth/login')
      })
      
    })
  }
}

// 处理折叠/展开事件的函数
const handleCollapse = () => {
  // 触发折叠/展开状态的切换
  useAdminStore().toggleCollapse()
}
</script>

<style lang="scss" scoped>
.navbar {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 15px;
  background-color: #ffffff;
  box-shadow: 0 1px 4px rgba(0, 21, 41, 0.1);
  border-bottom: 1px solid #e5e5e5;
  .flex-box {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 10px;
  }
  .page-title {
    margin-left: 10px;
    font-size: 20px;
    font-weight: bold;
    color: #001529;
  }
}



</style>