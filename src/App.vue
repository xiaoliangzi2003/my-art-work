<script setup>
import { computed, reactive, ref } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import {
  Briefcase,
  CollectionTag,
  DataAnalysis,
  Delete,
  Edit,
  Grid,
  Link,
  Monitor,
  Plus,
  Refresh,
  Search,
  Setting,
  Star,
  User,
  View
} from '@element-plus/icons-vue'

const activeSection = ref('dashboard')
const dialogVisible = ref(false)
const detailVisible = ref(false)
const importVisible = ref(false)
const previewVisible = ref(false)
const githubLoading = ref(false)
const selectedProject = ref(null)

const navItems = [
  { key: 'dashboard', label: '仪表盘', icon: Grid, desc: '总览与快捷操作' },
  { key: 'projects', label: '作品管理', icon: Briefcase, desc: '维护作品资料' },
  { key: 'tags', label: '技术标签', icon: CollectionTag, desc: '技术栈分组' },
  { key: 'analytics', label: '访问统计', icon: DataAnalysis, desc: '浏览与转化' },
  { key: 'settings', label: '系统设置', icon: Setting, desc: '展示偏好配置' }
]

const projects = ref([
  {
    id: 1,
    name: 'Smart CRM Dashboard',
    category: 'SaaS 后台',
    tech: ['Vue3', 'TypeScript', 'ECharts'],
    status: 'online',
    featured: false,
    updatedAt: '2026-04-21',
    repository: 'github.com/xiao/smart-crm',
    demo: 'smart-crm.dev',
    visits: 1864,
    stars: 238,
    sort: 1,
    summary: '面向销售团队的客户关系管理仪表盘，包含线索追踪、业绩趋势和客户画像。'
  },
  {
    id: 2,
    name: 'AI Prompt Studio',
    category: '开发者工具',
    tech: ['Vue3', 'Pinia', 'Monaco'],
    status: 'featured',
    featured: true,
    updatedAt: '2026-04-18',
    repository: 'github.com/xiao/prompt-studio',
    demo: 'prompt-studio.dev',
    visits: 3420,
    stars: 512,
    sort: 2,
    summary: '面向开发者的 Prompt 工作台，支持模板、变量、版本记录与运行结果归档。'
  },
  {
    id: 3,
    name: 'Cold Rolling MES',
    category: '企业业务系统',
    tech: ['SpringBoot', 'MyBatis', 'Oracle'],
    status: 'draft',
    featured: false,
    updatedAt: '2026-04-10',
    repository: 'private/mill-mes',
    demo: 'intranet only',
    visits: 946,
    stars: 88,
    sort: 3,
    summary: '冷轧生产过程管理系统，覆盖计划、工艺、质量和生产实绩查询。'
  },
  {
    id: 4,
    name: 'Portfolio Gallery',
    category: '个人作品站',
    tech: ['Vue3', 'Element Plus'],
    status: 'online',
    featured: false,
    updatedAt: '2026-03-30',
    repository: 'github.com/xiao/portfolio-gallery',
    demo: 'gallery.dev',
    visits: 1216,
    stars: 166,
    sort: 4,
    summary: '用于展示个人项目、技术栈和开发记录的作品集站点。'
  },
  {
    id: 5,
    name: 'Data Quality Console',
    category: '数据工具',
    tech: ['Node', 'PostgreSQL'],
    status: 'archived',
    featured: false,
    updatedAt: '2026-03-16',
    repository: 'github.com/xiao/data-quality',
    demo: 'quality-console.dev',
    visits: 754,
    stars: 72,
    sort: 5,
    summary: '数据质量规则配置与巡检看板，支持异常追踪和处理闭环。'
  }
])

selectedProject.value = projects.value[1]

const filters = reactive({
  keyword: '',
  status: 'all',
  tech: 'all',
  onlyFeatured: false
})

const projectForm = reactive({
  name: '',
  category: '',
  tech: '',
  status: 'draft',
  repository: '',
  demo: '',
  summary: '',
  featured: false
})

const githubImport = reactive({
  username: '',
  repos: []
})

const statusMap = {
  online: { label: '已上线', type: 'success' },
  featured: { label: '精选', type: 'primary' },
  draft: { label: '草稿', type: 'warning' },
  archived: { label: '归档', type: 'info' }
}

const currentNav = computed(() => navItems.find((item) => item.key === activeSection.value) || navItems[0])

const filteredProjects = computed(() => {
  return projects.value.filter((project) => {
    const keyword = filters.keyword.trim().toLowerCase()
    const matchKeyword =
      !keyword ||
      project.name.toLowerCase().includes(keyword) ||
      project.tech.join(' ').toLowerCase().includes(keyword) ||
      project.summary.toLowerCase().includes(keyword)
    const matchStatus = filters.status === 'all' || project.status === filters.status
    const matchTech = filters.tech === 'all' || project.tech.includes(filters.tech)
    const matchFeatured = !filters.onlyFeatured || project.featured
    return matchKeyword && matchStatus && matchTech && matchFeatured
  })
})

const allTechTags = computed(() => {
  const counts = new Map()
  projects.value.forEach((project) => {
    project.tech.forEach((tech) => counts.set(tech, (counts.get(tech) || 0) + 1))
  })
  return Array.from(counts, ([name, count]) => ({ name, count })).sort((a, b) => b.count - a.count)
})

const stats = computed(() => {
  const total = projects.value.length
  const online = projects.value.filter((item) => ['online', 'featured'].includes(item.status)).length
  const draft = projects.value.filter((item) => item.status === 'draft').length
  const stars = projects.value.reduce((sum, item) => sum + item.stars, 0)
  const visits = projects.value.reduce((sum, item) => sum + item.visits, 0)
  return [
    { label: '全部作品', value: total, meta: '覆盖 4 类作品', tone: 'violet' },
    { label: '在线展示', value: online, meta: `${Math.round((online / total) * 100)}% 已发布`, tone: 'cyan' },
    { label: 'GitHub Stars', value: stars.toLocaleString(), meta: '模拟仓库热度', tone: 'amber' },
    { label: '总访问量', value: visits.toLocaleString(), meta: `草稿 ${draft} 个待完善`, tone: 'rose' }
  ]
})

function switchSection(key) {
  activeSection.value = key
}

function selectProject(project) {
  selectedProject.value = project
}

function openDetail(project) {
  selectedProject.value = project
  detailVisible.value = true
}

function openPreview() {
  previewVisible.value = true
  ElMessage.success('已打开作品站预览面板')
}

function openGithubImport() {
  importVisible.value = true
}

function openProfile() {
  ElMessage.info('已进入开发者资料入口，可在这里扩展个人信息编辑。')
}

function createProject() {
  const nextId = Math.max(0, ...projects.value.map((item) => item.id)) + 1
  const tech = projectForm.tech.split(/[，,\s]+/).filter(Boolean)
  const project = {
    id: nextId,
    name: projectForm.name || 'Untitled Project',
    category: projectForm.category || '个人编程作品',
    tech: tech.length ? tech : ['Vue3'],
    status: projectForm.featured ? 'featured' : projectForm.status,
    featured: projectForm.featured,
    updatedAt: new Date().toISOString().slice(0, 10),
    repository: projectForm.repository || '待补充',
    demo: projectForm.demo || '待补充',
    visits: 0,
    stars: 0,
    sort: nextId,
    summary: projectForm.summary || '暂无简介'
  }
  projects.value.unshift(project)
  selectedProject.value = project
  Object.assign(projectForm, {
    name: '',
    category: '',
    tech: '',
    status: 'draft',
    repository: '',
    demo: '',
    summary: '',
    featured: false
  })
  dialogVisible.value = false
  activeSection.value = 'projects'
  ElMessage.success('作品已创建')
}

function inferTechTags(repo) {
  const tags = []
  const language = repo.language || ''
  const name = repo.name.toLowerCase()
  const description = (repo.description || '').toLowerCase()
  if (language) tags.push(language)
  if (name.includes('vue') || description.includes('vue')) tags.push('Vue3')
  if (name.includes('react') || description.includes('react')) tags.push('React')
  if (name.includes('vite') || description.includes('vite')) tags.push('Vite')
  if (name.includes('element') || description.includes('element plus')) tags.push('Element Plus')
  return Array.from(new Set(tags)).slice(0, 4)
}

async function fetchGithubRepos() {
  const username = githubImport.username.trim()
  if (!username) {
    ElMessage.warning('请先输入 GitHub 用户名')
    return
  }

  githubLoading.value = true
  try {
    const response = await fetch(`https://api.github.com/users/${encodeURIComponent(username)}/repos?sort=updated&per_page=30`)
    if (response.status === 404) {
      throw new Error('未找到这个 GitHub 用户')
    }
    if (!response.ok) {
      throw new Error('GitHub 仓库拉取失败，请稍后重试')
    }
    const repos = await response.json()
    githubImport.repos = repos.map((repo) => ({
      name: repo.name,
      fullName: repo.full_name,
      description: repo.description || '暂无仓库描述',
      homepage: repo.homepage || '',
      htmlUrl: repo.html_url,
      language: repo.language || 'Other',
      stars: repo.stargazers_count || 0,
      updatedAt: repo.updated_at ? repo.updated_at.slice(0, 10) : new Date().toISOString().slice(0, 10),
      tech: inferTechTags(repo),
      selected: false
    }))
    if (!githubImport.repos.length) {
      ElMessage.info('该用户暂无公开仓库')
      return
    }
    githubImport.repos[0].selected = true
    ElMessage.success(`已拉取 ${githubImport.repos.length} 个公开仓库`)
  } catch (error) {
    ElMessage.error(error.message || 'GitHub 仓库拉取失败')
  } finally {
    githubLoading.value = false
  }
}

function importGithubRepos() {
  const selected = githubImport.repos.filter((repo) => repo.selected)
  if (!selected.length) {
    ElMessage.warning('请至少选择一个仓库')
    return
  }
  selected.forEach((repo) => {
    const nextId = Math.max(0, ...projects.value.map((item) => item.id)) + 1
    projects.value.unshift({
      id: nextId,
      name: repo.name,
      category: 'GitHub 导入',
      tech: repo.tech.length ? repo.tech : [repo.language || 'Other'],
      status: 'draft',
      featured: false,
      updatedAt: repo.updatedAt,
      repository: repo.htmlUrl,
      demo: repo.homepage || '待补充',
      visits: 0,
      stars: repo.stars,
      sort: nextId,
      summary: repo.description || '从 GitHub 仓库导入的项目，请补充封面、演示地址和作品简介。'
    })
    repo.selected = false
  })
  selectedProject.value = projects.value[0]
  importVisible.value = false
  activeSection.value = 'projects'
  ElMessage.success(`已导入 ${selected.length} 个 GitHub 仓库`)
}

async function deleteProject(project) {
  try {
    await ElMessageBox.confirm(`确定删除「${project.name}」吗？删除后将从当前作品列表移除。`, '删除作品', {
      confirmButtonText: '删除',
      cancelButtonText: '取消',
      type: 'warning',
      confirmButtonClass: 'el-button--danger'
    })
    projects.value = projects.value.filter((item) => item.id !== project.id)
    selectedProject.value = projects.value[0] || null
    ElMessage.success('作品已删除')
  } catch {
    ElMessage.info('已取消删除')
  }
}
</script>

<template>
  <el-container class="app-shell">
    <el-aside width="280px" class="sidebar">
      <div class="brand">
        <div class="brand-mark">CF</div>
        <div>
          <strong>Codefolio</strong>
          <span>作品展示与管理工作台</span>
        </div>
      </div>

      <nav class="side-nav">
        <button
          v-for="item in navItems"
          :key="item.key"
          :class="{ active: activeSection === item.key }"
          @click="switchSection(item.key)"
        >
          <el-icon><component :is="item.icon" /></el-icon>
          <span>{{ item.label }}</span>
          <small>{{ item.desc }}</small>
        </button>
      </nav>

      <button class="profile" @click="openProfile">
        <div class="avatar">X</div>
        <div>
          <strong>开发者 Xiao</strong>
          <span>个人资料 / 偏好设置</span>
        </div>
      </button>
    </el-aside>

    <el-container>
      <el-header class="topbar">
        <div>
          <p class="eyebrow">{{ currentNav.desc }}</p>
          <h1>{{ currentNav.label }}</h1>
        </div>
        <div class="top-actions">
          <el-input v-model="filters.keyword" :prefix-icon="Search" placeholder="搜索作品、简介或技术栈" clearable />
          <el-button :icon="View" @click="openPreview">预览作品站</el-button>
          <el-button type="primary" :icon="Plus" @click="dialogVisible = true">新建作品</el-button>
        </div>
      </el-header>

      <el-main class="main">
        <section class="hero-panel">
          <div>
            <p class="eyebrow">Modern Portfolio Ops</p>
            <h2>把作品展示、技术标签和发布状态放进一个清爽的控制台。</h2>
            <p>当前是前端本地模拟管理版本，后续可以直接接 API、GitHub OAuth 或静态站生成流程。</p>
          </div>
          <div class="hero-actions">
            <el-button type="primary" :icon="Plus" @click="dialogVisible = true">添加作品</el-button>
            <el-button :icon="Link" @click="openGithubImport">导入 GitHub</el-button>
          </div>
        </section>

        <section class="stats-grid">
          <article v-for="stat in stats" :key="stat.label" class="stat-card">
            <div :class="['stat-icon', stat.tone]"></div>
            <span>{{ stat.label }}</span>
            <strong>{{ stat.value }}</strong>
            <small>{{ stat.meta }}</small>
          </article>
        </section>

        <template v-if="activeSection === 'dashboard' || activeSection === 'projects'">
          <section class="content-grid">
            <el-card class="project-panel" shadow="never">
              <template #header>
                <div class="panel-header">
                  <div>
                    <h2>作品列表</h2>
                    <p>支持筛选、预览、编辑、删除和 GitHub 导入。</p>
                  </div>
                  <div class="panel-actions">
                    <el-button :icon="Refresh" @click="ElMessage.success('列表已刷新')">刷新</el-button>
                    <el-button :icon="Link" @click="openGithubImport">导入 GitHub</el-button>
                  </div>
                </div>
              </template>

              <div class="filters">
                <el-input v-model="filters.keyword" placeholder="输入关键词筛选" clearable />
                <el-select v-model="filters.status" style="width: 128px">
                  <el-option label="全部状态" value="all" />
                  <el-option label="已上线" value="online" />
                  <el-option label="精选" value="featured" />
                  <el-option label="草稿" value="draft" />
                  <el-option label="归档" value="archived" />
                </el-select>
                <el-select v-model="filters.tech" style="width: 128px">
                  <el-option label="全部技术" value="all" />
                  <el-option v-for="tag in allTechTags" :key="tag.name" :label="tag.name" :value="tag.name" />
                </el-select>
                <el-checkbox v-model="filters.onlyFeatured">只看精选</el-checkbox>
              </div>

              <el-table :data="filteredProjects" class="project-table" height="510" highlight-current-row @row-click="selectProject">
                <el-table-column label="作品" min-width="240">
                  <template #default="{ row }">
                    <div class="project-name">
                      <div class="thumb">{{ row.name.slice(0, 1) }}</div>
                      <div>
                        <strong>{{ row.name }}</strong>
                        <span>{{ row.category }}</span>
                      </div>
                    </div>
                  </template>
                </el-table-column>
                <el-table-column label="技术栈" min-width="220">
                  <template #default="{ row }">
                    <el-tag v-for="tech in row.tech.slice(0, 3)" :key="tech" effect="plain" class="tech-tag">
                      {{ tech }}
                    </el-tag>
                  </template>
                </el-table-column>
                <el-table-column label="状态" width="110">
                  <template #default="{ row }">
                    <el-tag :type="statusMap[row.status].type">{{ statusMap[row.status].label }}</el-tag>
                  </template>
                </el-table-column>
                <el-table-column prop="visits" label="访问" width="100" sortable />
                <el-table-column prop="updatedAt" label="更新" width="120" />
                <el-table-column label="操作" width="210" fixed="right">
                  <template #default="{ row }">
                    <el-button link type="primary" :icon="Edit" @click.stop="openDetail(row)">编辑</el-button>
                    <el-button link type="primary" :icon="Monitor" @click.stop="openPreview">预览</el-button>
                    <el-button link type="danger" :icon="Delete" @click.stop="deleteProject(row)">删除</el-button>
                  </template>
                </el-table-column>
              </el-table>
            </el-card>

            <el-card class="detail-panel" shadow="never">
              <template #header>
                <div class="panel-header compact">
                  <h2>作品详情</h2>
                  <el-button text :icon="Star" @click="selectedProject && (selectedProject.featured = !selectedProject.featured)" />
                </div>
              </template>

              <div v-if="selectedProject" class="detail-content">
                <div class="cover">
                  <span>{{ selectedProject.category }}</span>
                  <strong>{{ selectedProject.name }}</strong>
                </div>
                <h3>{{ selectedProject.name }}</h3>
                <p>{{ selectedProject.summary }}</p>
                <div class="tag-row">
                  <el-tag v-for="tech in selectedProject.tech" :key="tech" effect="light">{{ tech }}</el-tag>
                </div>
                <el-descriptions :column="1" size="small" border>
                  <el-descriptions-item label="状态">{{ statusMap[selectedProject.status].label }}</el-descriptions-item>
                  <el-descriptions-item label="仓库">{{ selectedProject.repository }}</el-descriptions-item>
                  <el-descriptions-item label="演示">{{ selectedProject.demo }}</el-descriptions-item>
                  <el-descriptions-item label="排序">{{ selectedProject.sort }}</el-descriptions-item>
                </el-descriptions>
                <div class="detail-actions">
                  <el-button type="primary" @click="openDetail(selectedProject)">编辑资料</el-button>
                  <el-button @click="openPreview">打开预览</el-button>
                  <el-button type="danger" plain @click="deleteProject(selectedProject)">删除作品</el-button>
                </div>
              </div>
            </el-card>
          </section>
        </template>

        <section v-else-if="activeSection === 'tags'" class="simple-page">
          <el-card v-for="tag in allTechTags" :key="tag.name" shadow="never" class="tag-card">
            <strong>{{ tag.name }}</strong>
            <span>{{ tag.count }} 个作品使用</span>
            <el-progress :percentage="Math.min(100, tag.count * 25)" :show-text="false" />
          </el-card>
        </section>

        <section v-else-if="activeSection === 'analytics'" class="analytics-grid">
          <el-card v-for="project in projects" :key="project.id" shadow="never">
            <span>{{ project.name }}</span>
            <strong>{{ project.visits.toLocaleString() }}</strong>
            <small>访问量 / Stars {{ project.stars }}</small>
          </el-card>
        </section>

        <section v-else class="settings-grid">
          <el-card shadow="never">
            <h2>展示设置</h2>
            <el-form label-width="120px">
              <el-form-item label="默认展示">
                <el-radio-group model-value="featured">
                  <el-radio-button label="featured">精选优先</el-radio-button>
                  <el-radio-button label="newest">最新优先</el-radio-button>
                </el-radio-group>
              </el-form-item>
              <el-form-item label="显示访问量">
                <el-switch model-value />
              </el-form-item>
              <el-form-item label="公开 GitHub">
                <el-switch model-value />
              </el-form-item>
            </el-form>
          </el-card>
        </section>
      </el-main>
    </el-container>

    <el-dialog v-model="dialogVisible" title="新建作品" width="580px">
      <el-form :model="projectForm" label-width="96px">
        <el-form-item label="作品名称"><el-input v-model="projectForm.name" placeholder="例如 AI Prompt Studio" /></el-form-item>
        <el-form-item label="作品分类"><el-input v-model="projectForm.category" placeholder="开发者工具 / SaaS 后台 / 数据工具" /></el-form-item>
        <el-form-item label="技术栈"><el-input v-model="projectForm.tech" placeholder="Vue3, Pinia, Monaco" /></el-form-item>
        <el-form-item label="作品状态">
          <el-radio-group v-model="projectForm.status">
            <el-radio-button label="draft">草稿</el-radio-button>
            <el-radio-button label="online">已上线</el-radio-button>
            <el-radio-button label="archived">归档</el-radio-button>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="仓库地址"><el-input v-model="projectForm.repository" placeholder="github.com/..." /></el-form-item>
        <el-form-item label="演示地址"><el-input v-model="projectForm.demo" placeholder="https://..." /></el-form-item>
        <el-form-item label="作品简介"><el-input v-model="projectForm.summary" type="textarea" :rows="4" /></el-form-item>
        <el-form-item label="精选展示"><el-switch v-model="projectForm.featured" /></el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="createProject">保存作品</el-button>
      </template>
    </el-dialog>

    <el-dialog v-model="importVisible" title="按 GitHub 用户导入仓库" width="640px">
      <div class="github-search">
        <el-input
          v-model="githubImport.username"
          placeholder="输入 GitHub 用户名，例如 vuejs、antfu、your-name"
          clearable
          @keyup.enter="fetchGithubRepos"
        />
        <el-button type="primary" :loading="githubLoading" @click="fetchGithubRepos">拉取仓库</el-button>
      </div>
      <p class="github-hint">仅拉取该用户的公开仓库，导入后会作为本地作品草稿保存。</p>

      <div v-loading="githubLoading" class="repo-list">
        <el-empty v-if="!githubImport.repos.length" description="输入用户名后拉取公开仓库" />
        <label v-for="repo in githubImport.repos" :key="repo.fullName" class="repo-item">
          <el-checkbox v-model="repo.selected" />
          <div>
            <strong>{{ repo.name }}</strong>
            <span>{{ repo.description }}</span>
            <small>{{ repo.language }} · {{ repo.stars }} stars · {{ repo.updatedAt }}</small>
          </div>
        </label>
      </div>
      <template #footer>
        <el-button @click="importVisible = false">取消</el-button>
        <el-button type="primary" :disabled="!githubImport.repos.length" @click="importGithubRepos">确认导入</el-button>
      </template>
    </el-dialog>

    <el-drawer v-model="detailVisible" title="编辑作品资料" size="420px">
      <el-alert title="当前为前端模拟编辑入口，已预留后续接入接口的位置。" type="info" show-icon :closable="false" />
      <div class="drawer-preview" v-if="selectedProject">
        <h3>{{ selectedProject.name }}</h3>
        <p>{{ selectedProject.summary }}</p>
        <el-button type="primary" @click="detailVisible = false">完成</el-button>
      </div>
    </el-drawer>

    <el-drawer v-model="previewVisible" title="作品站预览" size="520px">
      <div class="site-preview">
        <div class="preview-hero">
          <span>Codefolio</span>
          <strong>{{ selectedProject?.name || '精选作品集' }}</strong>
          <p>{{ selectedProject?.summary || '这里展示你的编程作品、技术栈和项目亮点。' }}</p>
        </div>
        <el-button type="primary" @click="previewVisible = false">关闭预览</el-button>
      </div>
    </el-drawer>
  </el-container>
</template>
