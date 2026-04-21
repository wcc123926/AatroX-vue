<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import { Dialog, TransitionRoot, TransitionChild } from '@headlessui/vue'
import Breadcrumbs from '@/components/Breadcrumbs.vue'
import BaseCard from '@/components/Base/BaseCard.vue'
import BaseBtn from '@/components/Base/BaseBtn.vue'

const CATEGORIES = [
    { value: 'technology', label: '技术' },
    { value: 'product', label: '产品' },
    { value: 'design', label: '设计' },
    { value: 'marketing', label: '市场' },
]

const STATUS_OPTIONS = [
    { value: 'draft', label: '草稿', color: 'bg-gray-100 text-gray-700' },
    { value: 'published', label: '已发布', color: 'bg-green-100 text-green-700' },
    { value: 'archived', label: '已归档', color: 'bg-yellow-100 text-yellow-700' },
]

const generateMockData = () => {
    const data = []
    const titles = ['Vue 3 最佳实践指南', 'TypeScript 类型系统详解', 'Tailwind CSS 性能优化', '组件设计模式', '前端工程化实践', '响应式设计原理', '状态管理方案对比', '性能监控与优化', '前端安全策略', '移动端适配方案']
    const creators = ['张三', '李四', '王五', '赵六', '钱七']
    
    for (let i = 1; i <= 25; i++) {
        const category = CATEGORIES[Math.floor(Math.random() * CATEGORIES.length)]
        const status = STATUS_OPTIONS[Math.floor(Math.random() * STATUS_OPTIONS.length)]
        const createdDate = new Date(2024, Math.floor(Math.random() * 4), Math.floor(Math.random() * 28) + 1)
        const updatedDate = new Date(createdDate.getTime() + Math.random() * 30 * 24 * 60 * 60 * 1000)
        
        data.push({
            id: i,
            title: titles[Math.floor(Math.random() * titles.length)] + ` (${i})`,
            category: category.value,
            categoryLabel: category.label,
            status: status.value,
            statusLabel: status.label,
            statusColor: status.color,
            creator: creators[Math.floor(Math.random() * creators.length)],
            createdAt: formatDate(createdDate),
            updatedAt: formatDate(updatedDate),
        })
    }
    return data
}

const formatDate = (date) => {
    const year = date.getFullYear()
    const month = String(date.getMonth() + 1).padStart(2, '0')
    const day = String(date.getDate()).padStart(2, '0')
    const hours = String(date.getHours()).padStart(2, '0')
    const minutes = String(date.getMinutes()).padStart(2, '0')
    return `${year}-${month}-${day} ${hours}:${minutes}`
}

const allData = ref(generateMockData())
const isLoading = ref(false)
const hasError = ref(false)
const errorMessage = ref('')

const searchParams = reactive({
    keyword: '',
    status: '',
    category: '',
})

const pagination = reactive({
    currentPage: 1,
    pageSize: 10,
    total: 0,
})

const sortConfig = reactive({
    field: '',
    order: 'asc',
})

const isModalOpen = ref(false)
const isDeleteModalOpen = ref(false)
const isLoadingAction = ref(false)
const editingItem = ref(null)
const deletingItem = ref(null)

const form = reactive({
    title: '',
    category: '',
    status: '',
})

const formErrors = reactive({
    title: '',
    category: '',
    status: '',
})

const filteredData = computed(() => {
    let result = [...allData.value]
    
    if (searchParams.keyword) {
        const keyword = searchParams.keyword.toLowerCase()
        result = result.filter(item => 
            item.title.toLowerCase().includes(keyword) ||
            item.creator.toLowerCase().includes(keyword)
        )
    }
    
    if (searchParams.status) {
        result = result.filter(item => item.status === searchParams.status)
    }
    
    if (searchParams.category) {
        result = result.filter(item => item.category === searchParams.category)
    }
    
    if (sortConfig.field) {
        result.sort((a, b) => {
            let valueA = a[sortConfig.field]
            let valueB = b[sortConfig.field]
            
            if (typeof valueA === 'string') {
                valueA = valueA.toLowerCase()
                valueB = valueB.toLowerCase()
            }
            
            if (sortConfig.order === 'asc') {
                return valueA > valueB ? 1 : -1
            }
            return valueA < valueB ? 1 : -1
        })
    }
    
    return result
})

const paginatedData = computed(() => {
    pagination.total = filteredData.value.length
    const start = (pagination.currentPage - 1) * pagination.pageSize
    const end = start + pagination.pageSize
    return filteredData.value.slice(start, end)
})

const totalPages = computed(() => Math.ceil(pagination.total / pagination.pageSize))

const handleSearch = () => {
    pagination.currentPage = 1
}

const handleReset = () => {
    searchParams.keyword = ''
    searchParams.status = ''
    searchParams.category = ''
    pagination.currentPage = 1
    sortConfig.field = ''
    sortConfig.order = 'asc'
}

const handleSort = (field) => {
    if (sortConfig.field === field) {
        sortConfig.order = sortConfig.order === 'asc' ? 'desc' : 'asc'
    } else {
        sortConfig.field = field
        sortConfig.order = 'asc'
    }
}

const handlePageChange = (page) => {
    if (page >= 1 && page <= totalPages.value) {
        pagination.currentPage = page
    }
}

const openCreateModal = () => {
    editingItem.value = null
    form.title = ''
    form.category = ''
    form.status = 'draft'
    clearFormErrors()
    isModalOpen.value = true
}

const openEditModal = (item) => {
    editingItem.value = { ...item }
    form.title = item.title
    form.category = item.category
    form.status = item.status
    clearFormErrors()
    isModalOpen.value = true
}

const closeModal = () => {
    isModalOpen.value = false
    editingItem.value = null
    clearFormErrors()
}

const clearFormErrors = () => {
    formErrors.title = ''
    formErrors.category = ''
    formErrors.status = ''
}

const validateForm = () => {
    let isValid = true
    clearFormErrors()
    
    if (!form.title.trim()) {
        formErrors.title = '标题不能为空'
        isValid = false
    } else if (form.title.length < 2) {
        formErrors.title = '标题至少需要2个字符'
        isValid = false
    } else if (form.title.length > 100) {
        formErrors.title = '标题不能超过100个字符'
        isValid = false
    }
    
    if (!form.category) {
        formErrors.category = '请选择分类'
        isValid = false
    }
    
    if (!form.status) {
        formErrors.status = '请选择状态'
        isValid = false
    }
    
    return isValid
}

const handleSave = async () => {
    if (!validateForm()) return
    
    isLoadingAction.value = true
    
    try {
        await new Promise(resolve => setTimeout(resolve, 800))
        
        const categoryInfo = CATEGORIES.find(c => c.value === form.category)
        const statusInfo = STATUS_OPTIONS.find(s => s.value === form.status)
        
        if (editingItem.value) {
            const index = allData.value.findIndex(item => item.id === editingItem.value.id)
            if (index !== -1) {
                allData.value[index] = {
                    ...allData.value[index],
                    title: form.title,
                    category: form.category,
                    categoryLabel: categoryInfo?.label || form.category,
                    status: form.status,
                    statusLabel: statusInfo?.label || form.status,
                    statusColor: statusInfo?.color || 'bg-gray-100 text-gray-700',
                    updatedAt: formatDate(new Date()),
                }
            }
        } else {
            const newId = Math.max(...allData.value.map(item => item.id), 0) + 1
            const now = new Date()
            allData.value.unshift({
                id: newId,
                title: form.title,
                category: form.category,
                categoryLabel: categoryInfo?.label || form.category,
                status: form.status,
                statusLabel: statusInfo?.label || form.status,
                statusColor: statusInfo?.color || 'bg-gray-100 text-gray-700',
                creator: '当前用户',
                createdAt: formatDate(now),
                updatedAt: formatDate(now),
            })
        }
        
        closeModal()
    } catch (error) {
        console.error('保存失败:', error)
    } finally {
        isLoadingAction.value = false
    }
}

const openDeleteModal = (item) => {
    deletingItem.value = item
    isDeleteModalOpen.value = true
}

const closeDeleteModal = () => {
    isDeleteModalOpen.value = false
    deletingItem.value = null
}

const handleDelete = async () => {
    if (!deletingItem.value) return
    
    isLoadingAction.value = true
    
    try {
        await new Promise(resolve => setTimeout(resolve, 800))
        
        const index = allData.value.findIndex(item => item.id === deletingItem.value.id)
        if (index !== -1) {
            allData.value.splice(index, 1)
        }
        
        if (paginatedData.value.length === 0 && pagination.currentPage > 1) {
            pagination.currentPage--
        }
        
        closeDeleteModal()
    } catch (error) {
        console.error('删除失败:', error)
    } finally {
        isLoadingAction.value = false
    }
}

const getSortIcon = (field) => {
    if (sortConfig.field !== field) return '↕'
    return sortConfig.order === 'asc' ? '↑' : '↓'
}

const fetchData = async () => {
    isLoading.value = true
    hasError.value = false
    
    try {
        await new Promise(resolve => setTimeout(resolve, 500))
        pagination.total = filteredData.value.length
    } catch (error) {
        hasError.value = true
        errorMessage.value = '加载数据失败，请稍后重试'
    } finally {
        isLoading.value = false
    }
}

onMounted(() => {
    fetchData()
})
</script>

<template>
    <div class="container mx-auto px-4">
        <Breadcrumbs parentTitle="内容管理" subParentTitle="内容列表" />
        
        <BaseCard>
            <div class="mb-6">
                <div class="flex flex-wrap items-center gap-4">
                    <div class="flex-1 min-w-[200px]">
                        <input
                            v-model="searchParams.keyword"
                            type="text"
                            placeholder="搜索标题或创建人..."
                            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
                            @keyup.enter="handleSearch"
                        />
                    </div>
                    
                    <select
                        v-model="searchParams.status"
                        class="px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent min-w-[120px]"
                        @change="handleSearch"
                    >
                        <option value="">全部状态</option>
                        <option v-for="status in STATUS_OPTIONS" :key="status.value" :value="status.value">
                            {{ status.label }}
                        </option>
                    </select>
                    
                    <select
                        v-model="searchParams.category"
                        class="px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent min-w-[120px]"
                        @change="handleSearch"
                    >
                        <option value="">全部分类</option>
                        <option v-for="category in CATEGORIES" :key="category.value" :value="category.value">
                            {{ category.label }}
                        </option>
                    </select>
                    
                    <BaseBtn
                        class="bg-primary text-white hover:bg-purple-600 transition-colors"
                        @click="handleSearch"
                    >
                        搜索
                    </BaseBtn>
                    
                    <BaseBtn
                        class="border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors"
                        @click="handleReset"
                    >
                        重置
                    </BaseBtn>
                </div>
            </div>
            
            <div class="flex justify-between items-center mb-4">
                <div class="text-sm text-gray-500">
                    共 {{ pagination.total }} 条记录
                </div>
                <BaseBtn
                    class="bg-primary text-white hover:bg-purple-600 transition-colors"
                    @click="openCreateModal"
                >
                    + 新增内容
                </BaseBtn>
            </div>
            
            <div v-if="isLoading" class="py-16 text-center">
                <div class="inline-block animate-spin rounded-full h-12 w-12 border-4 border-purple-500 border-t-transparent"></div>
                <p class="mt-4 text-gray-500">加载中...</p>
            </div>
            
            <div v-else-if="hasError" class="py-16 text-center">
                <div class="text-red-500 text-5xl mb-4">⚠️</div>
                <p class="text-red-500 font-medium">{{ errorMessage }}</p>
                <BaseBtn
                    class="mt-4 bg-primary text-white hover:bg-purple-600 transition-colors"
                    @click="fetchData"
                >
                    重新加载
                </BaseBtn>
            </div>
            
            <div v-else-if="paginatedData.length === 0" class="py-16 text-center">
                <div class="text-gray-300 text-5xl mb-4">📋</div>
                <p class="text-gray-500 font-medium">暂无数据</p>
                <p class="text-gray-400 text-sm mt-2">点击"新增内容"按钮添加第一条数据</p>
            </div>
            
            <div v-else class="overflow-x-auto">
                <table class="w-full">
                    <thead>
                        <tr class="border-b border-gray-200">
                            <th
                                class="text-left py-3 px-4 text-gray-600 font-semibold cursor-pointer hover:text-purple-500 transition-colors whitespace-nowrap"
                                @click="handleSort('title')"
                            >
                                标题 {{ getSortIcon('title') }}
                            </th>
                            <th
                                class="text-left py-3 px-4 text-gray-600 font-semibold cursor-pointer hover:text-purple-500 transition-colors whitespace-nowrap"
                                @click="handleSort('category')"
                            >
                                分类 {{ getSortIcon('category') }}
                            </th>
                            <th
                                class="text-left py-3 px-4 text-gray-600 font-semibold cursor-pointer hover:text-purple-500 transition-colors whitespace-nowrap"
                                @click="handleSort('status')"
                            >
                                状态 {{ getSortIcon('status') }}
                            </th>
                            <th
                                class="text-left py-3 px-4 text-gray-600 font-semibold cursor-pointer hover:text-purple-500 transition-colors whitespace-nowrap"
                                @click="handleSort('creator')"
                            >
                                创建人 {{ getSortIcon('creator') }}
                            </th>
                            <th
                                class="text-left py-3 px-4 text-gray-600 font-semibold cursor-pointer hover:text-purple-500 transition-colors whitespace-nowrap"
                                @click="handleSort('createdAt')"
                            >
                                创建时间 {{ getSortIcon('createdAt') }}
                            </th>
                            <th
                                class="text-left py-3 px-4 text-gray-600 font-semibold cursor-pointer hover:text-purple-500 transition-colors whitespace-nowrap"
                                @click="handleSort('updatedAt')"
                            >
                                更新时间 {{ getSortIcon('updatedAt') }}
                            </th>
                            <th class="text-left py-3 px-4 text-gray-600 font-semibold whitespace-nowrap">
                                操作
                            </th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr
                            v-for="item in paginatedData"
                            :key="item.id"
                            class="border-b border-gray-100 hover:bg-gray-50 transition-colors"
                        >
                            <td class="py-4 px-4">
                                <div class="max-w-xs truncate text-sm font-medium text-gray-800" :title="item.title">
                                    {{ item.title }}
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <span class="text-sm text-gray-600">{{ item.categoryLabel }}</span>
                            </td>
                            <td class="py-4 px-4">
                                <span
                                    :class="['px-3 py-1 rounded-full text-xs font-medium', item.statusColor]"
                                >
                                    {{ item.statusLabel }}
                                </span>
                            </td>
                            <td class="py-4 px-4">
                                <span class="text-sm text-gray-600">{{ item.creator }}</span>
                            </td>
                            <td class="py-4 px-4">
                                <span class="text-sm text-gray-500">{{ item.createdAt }}</span>
                            </td>
                            <td class="py-4 px-4">
                                <span class="text-sm text-gray-500">{{ item.updatedAt }}</span>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center gap-2">
                                    <button
                                        class="text-purple-500 hover:text-purple-700 text-sm font-medium transition-colors"
                                        @click="openEditModal(item)"
                                    >
                                        编辑
                                    </button>
                                    <button
                                        class="text-red-500 hover:text-red-700 text-sm font-medium transition-colors"
                                        @click="openDeleteModal(item)"
                                    >
                                        删除
                                    </button>
                                </div>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
            
            <div v-if="pagination.total > 0" class="flex flex-wrap justify-between items-center mt-6 gap-4">
                <div class="text-sm text-gray-500">
                    显示第 {{ (pagination.currentPage - 1) * pagination.pageSize + 1 }} - 
                    {{ Math.min(pagination.currentPage * pagination.pageSize, pagination.total) }} 条
                </div>
                
                <div class="flex items-center gap-2">
                    <button
                        :disabled="pagination.currentPage <= 1"
                        class="px-3 py-1 border border-gray-300 rounded text-sm hover:bg-gray-50 disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
                        @click="handlePageChange(pagination.currentPage - 1)"
                    >
                        上一页
                    </button>
                    
                    <template v-for="page in totalPages" :key="page">
                        <button
                            v-if="page === 1 || page === totalPages || (page >= pagination.currentPage - 2 && page <= pagination.currentPage + 2)"
                            :class="[
                                'px-3 py-1 rounded text-sm transition-colors',
                                pagination.currentPage === page
                                    ? 'bg-primary text-white'
                                    : 'border border-gray-300 hover:bg-gray-50'
                            ]"
                            @click="handlePageChange(page)"
                        >
                            {{ page }}
                        </button>
                        <span
                            v-else-if="page === pagination.currentPage - 3 || page === pagination.currentPage + 3"
                            class="px-2 text-gray-400"
                        >
                            ...
                        </span>
                    </template>
                    
                    <button
                        :disabled="pagination.currentPage >= totalPages"
                        class="px-3 py-1 border border-gray-300 rounded text-sm hover:bg-gray-50 disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
                        @click="handlePageChange(pagination.currentPage + 1)"
                    >
                        下一页
                    </button>
                </div>
            </div>
        </BaseCard>
        
        <TransitionRoot as="template" :show="isModalOpen">
            <Dialog as="div" class="fixed inset-0 z-50 overflow-y-auto" @close="closeModal">
                <div class="min-h-screen px-4 text-center">
                    <TransitionChild
                        as="template"
                        enter="ease-out duration-300"
                        enter-from="opacity-0"
                        enter-to="opacity-100"
                        leave="ease-in duration-200"
                        leave-from="opacity-100"
                        leave-to="opacity-0"
                    >
                        <div class="fixed inset-0 bg-black bg-opacity-25" />
                    </TransitionChild>
                    
                    <span class="inline-block h-screen align-middle" aria-hidden="true">&#8203;</span>
                    
                    <TransitionChild
                        as="template"
                        enter="ease-out duration-300"
                        enter-from="opacity-0 scale-95"
                        enter-to="opacity-100 scale-100"
                        leave="ease-in duration-200"
                        leave-from="opacity-100 scale-100"
                        leave-to="opacity-0 scale-95"
                    >
                        <div class="inline-block w-full max-w-lg p-6 my-8 text-left align-middle bg-white rounded-lg shadow-xl transform transition-all">
                            <Dialog.Title as="h3" class="text-lg font-semibold text-gray-900 mb-6">
                                {{ editingItem ? '编辑内容' : '新增内容' }}
                            </Dialog.Title>
                            
                            <div class="space-y-4">
                                <div>
                                    <label class="block text-sm font-medium text-gray-700 mb-1">
                                        标题 <span class="text-red-500">*</span>
                                    </label>
                                    <input
                                        v-model="form.title"
                                        type="text"
                                        placeholder="请输入标题"
                                        :class="[
                                            'w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent',
                                            formErrors.title ? 'border-red-500' : 'border-gray-300'
                                        ]"
                                    />
                                    <p v-if="formErrors.title" class="mt-1 text-sm text-red-500">
                                        {{ formErrors.title }}
                                    </p>
                                </div>
                                
                                <div>
                                    <label class="block text-sm font-medium text-gray-700 mb-1">
                                        分类 <span class="text-red-500">*</span>
                                    </label>
                                    <select
                                        v-model="form.category"
                                        :class="[
                                            'w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent',
                                            formErrors.category ? 'border-red-500' : 'border-gray-300'
                                        ]"
                                    >
                                        <option value="">请选择分类</option>
                                        <option v-for="category in CATEGORIES" :key="category.value" :value="category.value">
                                            {{ category.label }}
                                        </option>
                                    </select>
                                    <p v-if="formErrors.category" class="mt-1 text-sm text-red-500">
                                        {{ formErrors.category }}
                                    </p>
                                </div>
                                
                                <div>
                                    <label class="block text-sm font-medium text-gray-700 mb-1">
                                        状态 <span class="text-red-500">*</span>
                                    </label>
                                    <select
                                        v-model="form.status"
                                        :class="[
                                            'w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent',
                                            formErrors.status ? 'border-red-500' : 'border-gray-300'
                                        ]"
                                    >
                                        <option value="">请选择状态</option>
                                        <option v-for="status in STATUS_OPTIONS" :key="status.value" :value="status.value">
                                            {{ status.label }}
                                        </option>
                                    </select>
                                    <p v-if="formErrors.status" class="mt-1 text-sm text-red-500">
                                        {{ formErrors.status }}
                                    </p>
                                </div>
                            </div>
                            
                            <div class="mt-8 flex justify-end gap-3">
                                <BaseBtn
                                    class="border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors"
                                    @click="closeModal"
                                    :disabled="isLoadingAction"
                                >
                                    取消
                                </BaseBtn>
                                <BaseBtn
                                    class="bg-primary text-white hover:bg-purple-600 transition-colors"
                                    @click="handleSave"
                                    :disabled="isLoadingAction"
                                >
                                    <span v-if="isLoadingAction">保存中...</span>
                                    <span v-else>保存</span>
                                </BaseBtn>
                            </div>
                        </div>
                    </TransitionChild>
                </div>
            </Dialog>
        </TransitionRoot>
        
        <TransitionRoot as="template" :show="isDeleteModalOpen">
            <Dialog as="div" class="fixed inset-0 z-50 overflow-y-auto" @close="closeDeleteModal">
                <div class="min-h-screen px-4 text-center">
                    <TransitionChild
                        as="template"
                        enter="ease-out duration-300"
                        enter-from="opacity-0"
                        enter-to="opacity-100"
                        leave="ease-in duration-200"
                        leave-from="opacity-100"
                        leave-to="opacity-0"
                    >
                        <div class="fixed inset-0 bg-black bg-opacity-25" />
                    </TransitionChild>
                    
                    <span class="inline-block h-screen align-middle" aria-hidden="true">&#8203;</span>
                    
                    <TransitionChild
                        as="template"
                        enter="ease-out duration-300"
                        enter-from="opacity-0 scale-95"
                        enter-to="opacity-100 scale-100"
                        leave="ease-in duration-200"
                        leave-from="opacity-100 scale-100"
                        leave-to="opacity-0 scale-95"
                    >
                        <div class="inline-block w-full max-w-md p-6 my-8 text-left align-middle bg-white rounded-lg shadow-xl transform transition-all">
                            <Dialog.Title as="h3" class="text-lg font-semibold text-gray-900 mb-4">
                                确认删除
                            </Dialog.Title>
                            
                            <div class="text-gray-600 mb-6">
                                确定要删除内容
                                <span class="font-semibold text-gray-800">「{{ deletingItem?.title }}」</span>
                                吗？此操作无法撤销。
                            </div>
                            
                            <div class="flex justify-end gap-3">
                                <BaseBtn
                                    class="border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors"
                                    @click="closeDeleteModal"
                                    :disabled="isLoadingAction"
                                >
                                    取消
                                </BaseBtn>
                                <BaseBtn
                                    class="bg-red-500 text-white hover:bg-red-600 transition-colors"
                                    @click="handleDelete"
                                    :disabled="isLoadingAction"
                                >
                                    <span v-if="isLoadingAction">删除中...</span>
                                    <span v-else>确认删除</span>
                                </BaseBtn>
                            </div>
                        </div>
                    </TransitionChild>
                </div>
            </Dialog>
        </TransitionRoot>
    </div>
</template>

<style lang="scss" scoped>
@media (max-width: 768px) {
    .container {
        padding-left: 1rem;
        padding-right: 1rem;
    }
    
    table {
        font-size: 0.75rem;
    }
    
    th, td {
        padding: 0.5rem 0.25rem;
    }
}
</style>
