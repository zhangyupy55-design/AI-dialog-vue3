<template>
  <el-dialog
    :title="isEdit ? '编辑文章' : '新增文章'"
    v-model="dialogVisible"
    width="50%"
    @close="handleClose"
  >
  <el-form :model="formData" :rules="rules" ref="formRef" label-width="120px">
    <el-form-item label="文章标题" prop="title">
      <el-input v-model="formData.title" placeholder="请输入文章标题" maxlength="200" show-word-limit clearable></el-input>
    </el-form-item>
    <el-form-item label="所属分类" prop="categoryId">
      <el-select v-model="formData.categoryId" placeholder="请选择分类" >
        <el-option v-for="item in props.categories" :key="item.value"  :label="item.label" :value="item.value"></el-option>
      </el-select>
    </el-form-item>
    <el-form-item label="文章摘要" prop="summary">
      <el-input v-model="formData.summary" type="textarea" placeholder="请输入文章摘要(可选)" maxlength="1000" show-word-limit  clearable :rows="4" ></el-input>
    </el-form-item>
    <el-form-item label="标签" prop="tags">
      <el-select v-model="formData.tagArray" placeholder="请输入文章标签" multiple filterable allow-create style="width: 100%;">
        <el-option v-for="tag in commonTags" :key="tag" :label="tag" :value="tag"></el-option>
      </el-select>
    </el-form-item>
    <el-form-item label="封面图片">
      <div class="cover-upload">
        <el-upload
        class="avatar-upload"
        :action="'/admin/upload'"
        :before-upload="beforeUpload"
        :http-request="handleUploadRequest"
        accept="image/*"
        :show-file-list="false"
        >
          <div v-if="!imageUrl" class="cover-placeholder">
            <p>点击上传封面</p>
          </div>
          <img v-else :src="imageUrl" alt="封面图片" class="cover-image">
        </el-upload>
        <div v-if="imageUrl" class="cover-remove">
          <el-button type="danger" size="default" @click="handleRemove">移除封面</el-button>
        </div>
      </div>
    </el-form-item>
    <el-form-item label="文章内容" prop="content">
      <RichTextEditor 
        v-model="formData.content"
        placeholder="请输入文章内容,支持富文本格式\n\n可以用加粗、斜体、列表、标题等格式来丰富文章内容"
        :maxCharCount="5000"
        @change="handleContentChange"
        @created="handleEditorCreated"
        min-height="400px"
        />
    </el-form-item>
  </el-form>
  <div v-if="btnPreview">
    <h3>内容预览</h3>
    <div v-html="formData.content"></div>
  </div>
  <template #footer>
      <el-button @click="btnPreview = !btnPreview">{{btnPreview ? '隐藏预览' : '预览效果'}}</el-button>
      <el-button @click="handleClose">取消</el-button>
      <el-button @click="handleSubmit" :loading="loading" type="primary">{{isEdit ? '更新文章' : '创建文章'}}</el-button>
    </template>
  </el-dialog>
</template>

<script setup>
import { ref,reactive,computed,defineEmits,nextTick,watch } from 'vue'
import { ElMessage } from 'element-plus'
import { createArticle,updateArticle,uploadFile} from '@/api/admin'
import { fileBaseURL } from '@/config/index'
import RichTextEditor from '@/components/RichTextEditor.vue'



// 富文本改变触发
const handleContentChange = (data) => {
  console.log(data,'富文本内容')
  formData.content = data.html
}

// 富文本创建触发
const editorInstance = ref(null)
const handleEditorCreated = (editor) => {
  editorInstance.value = editor
  // 编辑时设置内容
  if (formData.content && editor) {
    // 创建异步，通过nextTick()确保富文本编辑器实例创建完成
    nextTick(() => {
      editor.setHtml(formData.content) 
    })
  }
}


const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false
  },
  categories: {
    type: Array,
    default: () => []
  },
  article: {
    type: Object,
    default: () => ({})
  },
})

const commonTags = [
  '情绪管理', '焦虑', '抑郁', '压力', '睡眠', 
  '冥想', '正念', '放松', '心理健康', '自我成长',
  '人际关系', '工作压力', '学习方法', '生活技巧'
]

// 表单数据
const formData = reactive({
  "title": "",
  "content": "",
  "coverImage": "",
  "categoryId": null,
  "summary": "",
  "tags": "",
  "id": ""
})
// 表单校验规则
const rules = reactive({
  title: [
    { required: true, message: '请输入文章标题', trigger: 'blur' },
    { max: 200, message: '文章标题最多200个字符', trigger: 'blur' }
  ],
  categoryId: [
    { required: true, message: '请选择分类', trigger: 'change' }
  ],
  content: [
    { required: true, message: '请输入文章内容', trigger: 'blur' },
    { max: 5000, message: '文章内容最多5000个字符', trigger: 'blur' }
  ],
})



const emit = defineEmits(['update:modelValue','success'])
const dialogVisible = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
})

const isEdit = computed(() => !!props.article?.id)
// 监听编辑数据
watch(() => props.article, (newVal) => {
  if (newVal) {
    nextTick(() =>{
      // 编辑时，将数据赋值给表单
      Object.assign(formData, newVal)
      // 使用现有id
      businessId.value = newVal.id
      // 封面url
      imageUrl.value = newVal.coverImage ? fileBaseURL + newVal.coverImage : null
    })
    
  }
})

const handleClose = () => {
  // 重置表单
  formRef.value.resetFields()
  // 重置businessId
  businessId.value = null
  // 重置标签
  formData.tagArray = []
  // 重置封面图片和数据
  handleRemove()
  emit('update:modelValue', false)
}

// 上传前
const imageUrl = ref(null)
const beforeUpload = (file) => {
  const isImage = file.type.startsWith('image/')
  const isLt5M = file.size / 1024 / 1024 < 5
  if (!isImage) {
    ElMessage.error('请上传图片文件')
    return false
  }
  if (!isLt5M) {
    ElMessage.error('图片大小不能超过5MB')
    return false
  }
  return isImage
}

// 上传请求
const businessId = ref(null)
const handleUploadRequest = async ({file}) => {
  // UUID生成唯一标识
  businessId.value = crypto.randomUUID()
  
  const fileRes = await uploadFile(file,{
    businessId:businessId.value ,
  })

  // 拼接上传的图片路径
  imageUrl.value = fileBaseURL + fileRes.filePath
  // 赋值给表单数据
  formData.coverImage = fileRes.filePath
}


// 移除封面
const handleRemove = () => {
  imageUrl.value = null
  // 清空表单数据
  formData.coverImage = ''
}

// 预览效果
const btnPreview = ref(false)
// 加载状态
const loading = ref(false)
// 提交表单
const formRef = ref()
const handleSubmit = () => {
  formRef.value.validate((valid,fields) =>{
    if(valid){
      loading.value = true
    }
    const submitData = {
      ...formData,
      tags: formData.tagArray.join(',')
    }
    delete submitData.tagArray

    if (!isEdit.value){
      submitData.id = businessId.value
      createArticle(submitData).then(res => {
        loading.value = false
        emit('success')
        })
    }else{
      updateArticle(props.article.id,submitData).then(res => {
        loading.value = false
        emit('success')
        })
    }

    
  })
}

</script>

<style lang="scss" scoped>
.cover-placeholder {
  width: 200px;
  height: 120px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #8b949e;
  background: #f6f8fa;
}
.cover-image {
  width: 200px;
  height: 120px;
  display: block;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f6f8fa;
}
</style>