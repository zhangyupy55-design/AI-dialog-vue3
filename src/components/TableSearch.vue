<template>
  <el-form ref="ruleFormRef" :model="formData">
    <el-row :gutter="24">
      <template v-for="item in formItemAttrs" :key="item.prop">
          <!-- prop 是表单的属性，配合rules用于表单数据解析 -->
          <el-col v-bind="item.col">
            <el-form-item :label="item.label" :prop="item.prop">
              <component v-model="formData[item.prop]" :is="isComp(item.comp)" :placeholder="item.placeholder">
                <template v-if="item.comp === 'select'">
                  <el-option label="全部" value="" />
                  <el-option v-for="opt in item.options"
                    :key="opt.value" 
                    :label="opt.label" 
                    :value="opt.value" />       
                </template>
               </component>     
            </el-form-item>
          </el-col>
          
      </template>
    </el-row>
    <el-row>
      <el-button type="primary" @click="handleSearch">查询</el-button>
      <el-button @click="handleReset(ruleFormRef)"> 重置</el-button>
    </el-row>     
  </el-form>
  
</template>

<script setup>
import { ref,reactive,computed } from 'vue'

const formData = reactive({})


const props = defineProps({
  formItem: {
    type: Array,
    default: () => []
  }
})

const isComp = (comp) => {
  return {
    input:'el-input',
    select:'el-select'
  }[comp]
}
// 查询相关方法
const emit = defineEmits(['search'])
const handleSearch = () => {
  emit('search', formData)
}

// 重置相关方法
const ruleFormRef = ref()
const handleReset = (formEL) => {
  // 先重置表单，再触发查询事件
  if (!formEL) return
  formEL.resetFields()
  emit('search', formData)
}

const formItemAttrs = computed(() => {
  const {formItem} = props
  formItem.forEach(item => {
    item.col = { xs: 24 ,sm: 12 ,md: 8 ,lg: 6 ,xl: 6}
  })
  return formItem
})
</script>

<style lang="scss" scoped>
.el-form{
  padding-top: 10px;
}
</style>
