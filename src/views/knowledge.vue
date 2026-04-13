<template>
  <div>
    <!-- 顶部标题 -->
    <PageHead title="知识文章">
      <!-- #是v-slot的语法糖，用于在组件中使用插槽（slot）传递内容 -->
      <template #buttons>
        <el-button @click="handleEdit({})" type="primary">新增</el-button>
      </template>
    </PageHead>
    <!-- 搜索框 -->
    <TableSearch :formItem="formItem" @search="handleSearch"></TableSearch>
    <el-table :data="tableData" width="100%" ; margin-top="25px">
      <el-table-column  label="文章标题" fixed="left" width="500">
        <template #default="scope">
          <div style="display: flex;align-items: center;">
            <el-icon><timer /></el-icon>
            <span>{{scope.row.title}}</span>
          </div>
        </template>
      </el-table-column>
      <el-table-column  label="分类" width="200">
        <template #default="scope">
          <div style="display: flex;align-items: center;">
            <el-icon><timer /></el-icon>
            <span>{{scope.row.categoryName}}</span>
          </div>
        </template>
      </el-table-column>
      <el-table-column prop="authorName" width="150px" label="作者" />
      <el-table-column prop="readCount" width="150px" label="阅读量" />
      <el-table-column prop="updatedAt" width="150px" label="发布时间" />
      <el-table-column  label="操作" width="240" fixed="right">
        <template #default="scope">
          <el-button  @click="handleEdit(scope.row)" text type="primary" >编辑</el-button>  
          <el-button  @click="handlePublish(scope.row)" v-if="scope.row.status === 0 || scope.row.status === 2" text type="success">发布</el-button>
          <el-button  @click="handleUnpublish(scope.row)" v-if="scope.row.status === 1" text type="warning">下线</el-button>
          <el-button  @click="handleDelete(scope.row)" text type="danger" >删除</el-button>
        </template>
      </el-table-column>
    </el-table>
    <el-pagination
     style="margin-top: 25px;"
     layout="prev, pager, next"
     :total="pagination.total"
     :page-size="pagination.size" 
     @change="handleChange"
     @update:page-size="handleChange"
    />
    <!-- 文章详情弹窗  
     绑定子组件的 modelValue 属性
     并监听子组件的 update:modelValue 事件
     把父组件的 dialogVisible 变量传进去
     等价于
      :modelValue="dialogVisible"
      @update:modelValue="dialogVisible = $event"-->     
    <ArticleDialog v-model:modelValue="dialogVisible" :article="currentArticle" :categories="categories" @success="handleSuccess"></ArticleDialog>
  </div>
</template>

<script setup>
import { ref, onMounted, reactive } from 'vue'
import PageHead from '@/components/PageHead.vue'
import TableSearch from '@/components/TableSearch.vue'
import ArticleDialog from '@/components/ArticleDialog.vue'
import { categoryTree, articlePage, getArticleDetail,changeArticleStatus,deleteArticle } from '@/api/admin'
import {ElMessageBox,ElMessage} from 'element-plus'


// 搜索框配置
const formItem = [
  { comp:'input', prop:'title', label:'文章标题', placeholder:'请输入文章标题' },
  { comp:'select', prop:'categoryId', label:'分类', placeholder:'请选择分类' },
  { comp:'select', prop:'status', label:'状态', placeholder:'请选择状态', options:[
    {label:'草稿',value:'0'},
    {label:'已发布',value:'1'},
    {label:'已下线',value:'2'}
  ]}
]
// 分类映射表
const categoryMap = reactive({})
// 分类选项,用来给formItem[1].options赋值添加下拉框选项
const categories = ref([])
// 文章列表
const tableData = ref([])
// 分页参数
const pagination = reactive({
  currentPage:1,
  size:10,
  total:0,
})
// 保存搜索条件
const searchParams = reactive({})

// 新增和编辑
const dialogVisible = ref(false)
// 准备传递给子组件的数据
const currentArticle = ref(null)
// 编辑文章
const handleEdit = async (row) => {
  if (!row.id) {
    // 新增
    currentArticle.value = {}
    dialogVisible.value = true
  }else{
    // 进入编辑
    getArticleDetail(row.id).then((res) => {
    currentArticle.value = res
    dialogVisible.value = true
    })
  }
  
}
// 新增和编辑成功后刷新列表
const handleSuccess = () => {
  // 刷新列表
  dialogVisible.value = false
  handleSearch()
}

// 发布文章
const handlePublish = async (row) => {
  ElMessageBox.confirm(
    `确认发布文章${row.title}吗？`,
    '确认',
    {
      confirmButtonText: '确认发布',
      cancelButtonText: '取消',
      type: 'info'
    }
  ).then(() => {
    changeArticleStatus(row.id,{status:1}).then(() => {
      ElMessage.success('发布成功')
      handleSearch()
    })
  })
}
// 下线文章
const handleUnpublish = (row) => {
  ElMessageBox.confirm(
    `确认下线文章${row.title}吗？`,
    '确认',
    {
      confirmButtonText: '确认下线',
      cancelButtonText: '取消',
      type: 'warning'
    }
  ).then(() => {
    changeArticleStatus(row.id,{status:2}).then(() => {
      ElMessage.success('下线成功')
      handleSearch()
    })
  })
}
// 删除文章
const handleDelete = (row) => {
    ElMessageBox.confirm(
    `确认删除文章${row.title}吗？`,
    '确认',
    {
      confirmButtonText: '确认删除',
      cancelButtonText: '取消',
      type: 'danger'
    }
  ).then(() => {
    deleteArticle(row.id).then(() => {
      ElMessage.success('删除成功')
      handleSearch()
    })
  })
}



// 分页相关方法
const handleChange = (page) => {
  pagination.currentPage = page
  
  handleSearch()
}


// 搜索分页内容
const handleSearch = async (formData) => {
  if (formData) {
    Object.assign(searchParams, formData)
  }
  const params = {
    ...pagination,
    ...searchParams
  }
  const {records,total} = await articlePage(params)
  console.log(records,total,'分页查询结果')
  tableData.value = records
  pagination.total = total

}

// 挂载完立即获取分类树
onMounted(async () => {
  const data = await categoryTree()
  categories.value = data.map(item => {
    categoryMap[item.id] = item.categoryName
    console.log(categoryMap,'categoryMap')
    return {
      label:item.categoryName,
      value:item.id
    }   
  })
  console.log(categories.value,'categories.value')
  formItem[1].options = categories.value

  // 获取列表
  handleSearch()
})
</script>
