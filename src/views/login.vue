<template>
  <div class="container">
    <div class="title">
      <div class="back-home">
        <el-icon><Back /></el-icon>
        <span @click="router.push('/home')" style="cursor: pointer;">返回首页</span>
      </div>

      <div class="title-text">
        <h2 style="margin-bottom: 10px;">登录您的账户</h2>
        <p style="padding: 0 10px;">请输入您的登录信息</p>
      </div>
    </div>
    <div class="form-container">
      <el-form
        ref="ruleFormRef"
        :model="formData"
        :rules="rules"
        label-position="top"
      >
      <el-form-item label="用户名或邮箱" prop="username">
        <el-input size="large" v-model="formData.username" placeholder="请输入用户名"></el-input>
      </el-form-item>
      <el-form-item  label="密码" prop="password">
        <el-input  size="large" show-password v-model="formData.password" placeholder="请输入密码" type="password"></el-input>
      </el-form-item>
      <el-button class="btn" size="large" type="primary" @click="submitForm(ruleFormRef)">登录</el-button>
    </el-form>
    <div class="footer">
      <p>还没有账户？<router-link to="/auth/register">去注册</router-link></p>
    </div>
    </div>
  </div>
  
</template>

<script setup>
import { ref, reactive } from 'vue'
import { Login } from '@/api/admin'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'

const ruleFormRef = ref()

const formData = reactive({
  username: '',
  password: ''
})

const rules = reactive({
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' }
  ]
})

const router = useRouter()

const submitForm = async (formEl) => {
  if (!formEl) return
  await formEl.validate((valid,fields) =>{
    if (valid) {
      Login(formData).then(data =>{
        if(!data.token){
          return console.error('登入失败')
        }
        localStorage.setItem('token',data.token)
        localStorage.setItem('userInfo',JSON.stringify(data.userInfo))
        // 根据用户角色跳转页面
        if(data.userInfo.userType === 2){
          router.push('/back/dashboard')
        }else{
          router.push('/')
          ElMessage.success('登录成功')
        }
      })
    }
  })
}



</script>

<style lang="scss" scoped>
.container {
    
    width: 384px;
    margin: 0 auto;
    .title {
      .back-home {
        margin-bottom: 60px;
      }
      .title-text {
        text-align: center;
        h2 {
          font-size: 36px;          
        }
        p {
          font-size: 18px;
          color: #6b7280;
        }
      }
    }
    .form-container {
      margin-top: 30px;
      .btn {
        margin-top: 48px;
        width: 100%;
      }
      .footer {
        padding: 30px;
        text-align: center;
      }
    }
}


</style>