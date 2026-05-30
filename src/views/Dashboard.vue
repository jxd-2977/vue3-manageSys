<template>
  <div class="dashboard">
    <!-- 统计卡片 -->
    <el-row :gutter="20" class="stat-cards">
      <el-col :xs="24" :sm="12" :md="6" v-for="(item, index) in statCards" :key="index">
        <el-card shadow="hover" class="stat-card">
          <div class="stat-content">
            <div class="stat-info">
              <div class="stat-title">{{ item.title }}</div>
              <div class="stat-value">{{ item.value }}</div>
              <div class="stat-trend" :class="item.trend > 0 ? 'up' : 'down'">
                <el-icon><ArrowUp v-if="item.trend > 0" /><ArrowDown v-else /></el-icon>
                <span>{{ Math.abs(item.trend) }}%</span>
                <span class="trend-text">较上周</span>
              </div>
            </div>
            <div class="stat-icon" :style="{ background: item.iconBg }">
              <el-icon :size="28"><component :is="item.icon" /></el-icon>
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 图表区域 -->
    <el-row :gutter="20" class="chart-row">
      <el-col :xs="24" :md="16">
        <el-card shadow="hover">
          <template #header>
            <div class="card-header">
              <span>访问趋势</span>
              <el-radio-group size="small" v-model="chartPeriod">
                <el-radio-button label="week">近7天</el-radio-button>
                <el-radio-button label="month">近30天</el-radio-button>
              </el-radio-group>
            </div>
          </template>
          <div class="chart-placeholder">
            <el-empty description="图表区域（可集成 ECharts）" />
          </div>
        </el-card>
      </el-col>

      <el-col :xs="24" :md="8">
        <el-card shadow="hover">
          <template #header>
            <span>快捷操作</span>
          </template>
          <div class="quick-actions">
            <div 
              class="action-item" 
              v-for="(action, index) in quickActions" 
              :key="index"
              @click="$router.push(action.path)"
            >
              <el-icon :size="24" :color="action.color">
                <component :is="action.icon" />
              </el-icon>
              <span>{{ action.title }}</span>
            </div>
          </div>
        </el-card>

        <el-card shadow="hover" style="margin-top: 20px;">
          <template #header>
            <span>系统公告</span>
          </template>
          <div class="notice-list">
            <div 
              class="notice-item" 
              v-for="(notice, index) in notices" 
              :key="index"
            >
              <el-tag :type="notice.type" size="small">{{ notice.tag }}</el-tag>
              <span class="notice-content">{{ notice.content }}</span>
              <span class="notice-time">{{ notice.time }}</span>
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import {
  User, Document, DataAnalysis, Monitor,
  ArrowUp, ArrowDown, Plus, Edit, Setting,
  Bell
} from '@element-plus/icons-vue'

const chartPeriod = ref('week')

const statCards = ref([
  {
    title: '用户总数',
    value: '1,234',
    trend: 12.5,
    icon: User,
    iconBg: '#409eff20'
  },
  {
    title: '今日登录',
    value: '89',
    trend: 5.2,
    icon: Monitor,
    iconBg: '#67c23a20'
  },
  {
    title: '文档数量',
    value: '456',
    trend: -2.1,
    icon: Document,
    iconBg: '#e6a23c20'
  },
  {
    title: '系统负载',
    value: '32%',
    trend: 1.8,
    icon: DataAnalysis,
    iconBg: '#f56c6c20'
  }
])

const quickActions = ref([
  { title: '添加用户', icon: Plus, path: '/user/add', color: '#409eff' },
  { title: '用户列表', icon: User, path: '/user/list', color: '#67c23a' },
  { title: '系统设置', icon: Setting, path: '/system', color: '#e6a23c' },
  { title: '编辑文档', icon: Edit, path: '/docs', color: '#f56c6c' }
])

const notices = ref([
  { tag: '更新', type: 'primary', content: '系统已升级至 v2.0.0', time: '2024-01-15' },
  { tag: '通知', type: 'warning', content: '请及时修改初始密码', time: '2024-01-14' },
  { tag: '公告', type: 'success', content: '新功能上线：数据导出', time: '2024-01-13' }
])
</script>

<style scoped>
.dashboard {
  padding: 0;
}

/* 统计卡片 */
.stat-cards {
  margin-bottom: 20px;
}

.stat-card {
  border-radius: 12px;
  transition: transform 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-4px);
}

.stat-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.stat-info {
  flex: 1;
}

.stat-title {
  font-size: 14px;
  color: #909399;
  margin-bottom: 8px;
}

.stat-value {
  font-size: 28px;
  font-weight: 700;
  color: #303133;
  margin-bottom: 8px;
}

.stat-trend {
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 4px;
}

.stat-trend.up {
  color: #67c23a;
}

.stat-trend.down {
  color: #f56c6c;
}

.trend-text {
  color: #909399;
  margin-left: 4px;
}

.stat-icon {
  width: 56px;
  height: 56px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #409eff;
}

/* 图表区域 */
.chart-row {
  margin-top: 20px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.chart-placeholder {
  height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* 快捷操作 */
.quick-actions {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
}

.action-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 16px;
  border-radius: 8px;
  background: #f5f7fa;
  cursor: pointer;
  transition: all 0.3s ease;
}

.action-item:hover {
  background: #ecf5ff;
  transform: translateY(-2px);
}

.action-item span {
  font-size: 13px;
  color: #606266;
}

/* 公告列表 */
.notice-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.notice-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 0;
  border-bottom: 1px solid #f0f2f5;
}

.notice-item:last-child {
  border-bottom: none;
}

.notice-content {
  flex: 1;
  font-size: 13px;
  color: #606266;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.notice-time {
  font-size: 12px;
  color: #c0c4cc;
  white-space: nowrap;
}
</style>
