<template>
  <div class="user-form">
    <el-card>
      <template #header>
        <span class="title">{{ isEdit ? '编辑用户' : '新增用户' }}</span>
      </template>

      <el-form
        :model="form"
        :rules="rules"
        ref="formRef"
        label-width="100px"
        style="max-width: 600px"
      >
        <el-form-item label="用户名" prop="username">
          <el-input
            v-model="form.username"
            :disabled="isEdit"
            placeholder="请输入用户名"
          />
        </el-form-item>

        <el-form-item label="密码" prop="password">
          <el-input
            v-model="form.password"
            type="password"
            show-password
            :placeholder="isEdit ? '不填则不修改' : '请输入密码'"
          />
        </el-form-item>

        <el-form-item label="昵称" prop="nickname">
          <el-input v-model="form.nickname" placeholder="请输入昵称" />
        </el-form-item>

        <el-form-item label="角色" prop="role">
          <el-select v-model="form.role" placeholder="请选择角色" style="width: 100%">
            <el-option label="ADMIN" value="ADMIN" />
            <el-option label="GUEST" value="GUEST" />
          </el-select>
        </el-form-item>

        <el-form-item label="状态" prop="status">
          <el-switch
            v-model="form.status"
            :active-value="1"
            :inactive-value="0"
            active-text="正常"
            inactive-text="禁用"
          />
        </el-form-item>

        <el-form-item>
          <el-button type="primary" @click="handleSubmit">
            <component :is="Icons.Check" />
            提交
          </el-button>
          <el-button @click="handleCancel">
            <component :is="Icons.Close" />
            取消
          </el-button>
        </el-form-item>
      </el-form>
    </el-card>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import * as Icons from '@element-plus/icons-vue'
import request from '@/utils/request'

const route = useRoute()
const router = useRouter()
const formRef = ref(null)

// 判断是否为编辑模式
const isEdit = computed(() => !!route.query.id)

// 表单数据
const form = reactive({
  id: null,
  username: '',
  password: '',
  nickname: '',
  role: 'GUEST',
  status: 1
})

// 表单校验规则
const rules = {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' }
  ],
  password: [
    {
      validator: (rule, value, callback) => {
        if (!isEdit.value && !value) {
          callback(new Error('请输入密码'))
        } else {
          callback()
        }
      },
      trigger: 'blur'
    }
  ],
  nickname: [
    { required: true, message: '请输入昵称', trigger: 'blur' }
  ],
  role: [
    { required: true, message: '请选择角色', trigger: 'change' }
  ],
  status: [
    { required: true, message: '请选择状态', trigger: 'change' }
  ]
}

// 获取用户详情（编辑模式）
async function fetchUserDetail(id) {
  try {
    const res = await request.get(`/api/user/${id}`)
    if (res.code === 200) {
      const userData = res.data
      form.id = userData.id
      form.username = userData.username
      form.nickname = userData.nickname
      form.role = userData.role
      form.status = userData.status
      // 密码不回填
      form.password = ''
    } else {
      ElMessage.error(res.message || '获取用户信息失败')
    }
  } catch (error) {
    ElMessage.error('获取用户信息失败')
    console.error(error)
  }
}

// 提交表单
async function handleSubmit() {
  try {
    await formRef.value.validate()
  } catch (error) {
    return
  }

  try {
    if (isEdit.value) {
      // 编辑模式：调用 PUT /api/user
      const updateData = {
        id: form.id,
        nickname: form.nickname,
        role: form.role,
        status: form.status
      }
      const res = await request.put('/api/user', updateData)
      if (res.code === 200) {
        ElMessage.success('更新成功')
        router.push('/user/list')
      } else {
        ElMessage.error(res.message || '更新失败')
      }
    } else {
      // 新增模式：调用 POST /api/user
      const addData = {
        username: form.username,
        password: form.password,
        nickname: form.nickname,
        role: form.role,
        status: form.status
      }
      const res = await request.post('/api/user', addData)
      if (res.code === 200) {
        ElMessage.success('添加成功')
        router.push('/user/list')
      } else {
        ElMessage.error(res.message || '添加失败')
      }
    }
  } catch (error) {
    ElMessage.error(isEdit.value ? '更新失败' : '添加失败')
    console.error(error)
  }
}

// 取消按钮
function handleCancel() {
  router.push('/user/list')
}

// 页面加载时，如果是编辑模式则获取用户详情
onMounted(() => {
  if (isEdit.value) {
    fetchUserDetail(route.query.id)
  }
})
</script>

<style scoped>
.user-form {
  padding: 20px;
}

.title {
  font-size: 18px;
  font-weight: bold;
}

:deep(.el-form-item) {
  margin-bottom: 22px;
}

:deep(.el-button) {
  margin-right: 10px;
}
</style>
