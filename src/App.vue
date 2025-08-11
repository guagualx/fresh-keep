<script setup>
// 我们新引入了 computed 和 dayjs
import { ref, computed } from 'vue'
import dayjs from 'dayjs'

const items = ref([])
const newItemName = ref('')
const newExpiryDate = ref('')

// --- 这是我们新的“计算属性” ---
// 它就像一个聪明的加工厂，会根据原始的 items 仓库，自动计算出一个带有更多信息的新列表。
// 而且只有当 items 变化时，它才会重新计算，非常高效！
const processedItems = computed(() => {
  return items.value.map(item => {
    const today = dayjs()
    const expiry = dayjs(item.expiryDate)
    const remainingDays = expiry.diff(today, 'day') // 计算天数差

    let status = 'normal' // 默认状态
    if (remainingDays <= 0) {
      status = 'expired' // 已过期
    } else if (remainingDays <= 7) {
      status = 'expiring' // 临期
    }

    return {
      ...item, // 包含原始物品的所有信息 (id, name, expiryDate)
      remainingDays, // 额外添加：剩余天数
      status, // 额外添加：状态 (normal, expiring, expired)
    }
  }).sort((a, b) => a.remainingDays - b.remainingDays); // 按剩余天数升序排序
})

function addItem() {
  if (!newItemName.value || !newExpiryDate.value) {
    alert('请填写物品名称和保质期！')
    return
  }

  const newItem = {
    id: Date.now(),
    name: newItemName.value,
    expiryDate: newExpiryDate.value
  }
  items.value.push(newItem)

  newItemName.value = ''
  newExpiryDate.value = ''
}
</script>

<template>
  <main>
    <h1>我的保质期追踪器</h1>

    <form @submit.prevent="addItem">
      <!-- ... 表单部分代码不变 ... -->
      <h3>添加新物品</h3>
      <input type="text" placeholder="例如：牛奶" v-model="newItemName">
      <input type="date" v-model="newExpiryDate">
      <button type="submit">添加</button>
    </form>
    
    <div class="item-list">
      <h2>物品列表</h2>
      <ul v-if="processedItems.length > 0">
        <!-- 注意！我们现在循环的是加工后的 processedItems -->
        <!-- :class="item.status" 会给 li 标签加上 'normal', 'expiring', 或 'expired' 的类名 -->
        <li v-for="item in processedItems" :key="item.id" :class="item.status" class="item">
          <span class="item-name">{{ item.name }}</span>
          <span class="item-date">
            <!-- 根据剩余天数显示不同的文本 -->
            <template v-if="item.remainingDays > 0">
              还剩 <strong>{{ item.remainingDays }}</strong> 天过期 ({{ item.expiryDate }})
            </template>
            <template v-else-if="item.remainingDays === 0">
              <strong>今天过期</strong> ({{ item.expiryDate }})
            </template>
            <template v-else>
              已过期 <strong>{{ -item.remainingDays }}</strong> 天 ({{ item.expiryDate }})
            </template>
          </span>
        </li>
      </ul>
      <p v-else class="empty-message">
        还没有任何物品，快去添加吧！
      </p>
    </div>

  </main>
</template>

<style>
/* ... (前面已有的样式保持不变) ... */
body { background-color: #f0f2f5; color: #333; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif; }
main { max-width: 600px; margin: 40px auto; padding: 20px; }
h1, h2, h3 { text-align: center; color: #2c3e50; }
h1 { margin-bottom: 40px; }
h2 { margin-top: 40px; margin-bottom: 20px; }
h3 { margin: 0; padding-right: 15px; text-align: left; }
form { background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); display: flex; gap: 10px; align-items: center; }
input[type="text"], input[type="date"] { flex-grow: 1; padding: 10px; border: 1px solid #ddd; border-radius: 4px; font-size: 16px; }
button { padding: 10px 20px; border: none; background-color: #42b983; color: white; border-radius: 4px; cursor: pointer; font-size: 16px; transition: background-color 0.2s; }
button:hover { background-color: #34966a; }
.item-list { margin-top: 40px; }
ul { list-style: none; padding: 0; }
.item { background: #fff; padding: 15px 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; border-left: 5px solid transparent; transition: border-color 0.3s; }
.item-name { font-weight: 600; }
.item-date { font-size: 14px; color: #666; }
.empty-message { text-align: center; color: #888; margin-top: 20px; }

/* --- 这是我们新增的、用来显示状态的样式！ --- */
.item.normal { border-left-color: #42b983; } /* 正常（绿色） */
.item.expiring { border-left-color: #f0ad4e; } /* 临期（橙色） */
.item.expired { border-left-color: #d9534f; opacity: 0.7; } /* 过期（红色） */
.item.expired .item-name { text-decoration: line-through; } /* 给过期物品名字加上删除线 */

strong { color: #2c3e50; }
</style>