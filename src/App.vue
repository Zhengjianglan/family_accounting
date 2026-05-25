<script setup>
import { computed, ref, watch } from 'vue'

const STORAGE_KEY = 'family-accounting-book-v1'

const defaultState = {
  members: [
    { id: crypto.randomUUID(), name: '自己' }
  ],
  currentMemberId: null,
  records: []
}
defaultState.currentMemberId = defaultState.members[0].id

function safeLoad() {
  const raw = localStorage.getItem(STORAGE_KEY)
  if (!raw) return structuredClone(defaultState)

  try {
    const data = JSON.parse(raw)
    if (!Array.isArray(data.members) || !Array.isArray(data.records)) throw new Error('bad format')
    if (!data.currentMemberId && data.members[0]) data.currentMemberId = data.members[0].id
    return data
  } catch {
    return structuredClone(defaultState)
  }
}

const state = ref(safeLoad())

watch(
  state,
  (val) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(val))
  },
  { deep: true }
)

const newMemberName = ref('')
const form = ref({
  type: 'expense',
  amount: '',
  category: '',
  note: '',
  date: new Date().toISOString().slice(0, 10)
})

const currentMember = computed(() =>
  state.value.members.find((m) => m.id === state.value.currentMemberId) || null
)

const currentRecords = computed(() =>
  state.value.records.filter((r) => r.memberId === state.value.currentMemberId)
)

const summary = computed(() => {
  const income = currentRecords.value
    .filter((r) => r.type === 'income')
    .reduce((sum, r) => sum + r.amount, 0)
  const expense = currentRecords.value
    .filter((r) => r.type === 'expense')
    .reduce((sum, r) => sum + r.amount, 0)
  return { income, expense, balance: income - expense }
})

function addMember() {
  const name = newMemberName.value.trim()
  if (!name) return
  const member = { id: crypto.randomUUID(), name }
  state.value.members.push(member)
  state.value.currentMemberId = member.id
  newMemberName.value = ''
}

function removeMember(id) {
  if (state.value.members.length === 1) {
    alert('至少保留一个家庭成员')
    return
  }
  const member = state.value.members.find((m) => m.id === id)
  if (!member) return
  const ok = confirm(`确认删除成员“${member.name}”及其账目？`)
  if (!ok) return

  state.value.members = state.value.members.filter((m) => m.id !== id)
  state.value.records = state.value.records.filter((r) => r.memberId !== id)

  if (state.value.currentMemberId === id) {
    state.value.currentMemberId = state.value.members[0].id
  }
}

function submitRecord() {
  const amount = Number(form.value.amount)
  if (!currentMember.value) {
    alert('请先选择成员')
    return
  }
  if (!Number.isFinite(amount) || amount <= 0) {
    alert('金额必须大于 0')
    return
  }

  state.value.records.unshift({
    id: crypto.randomUUID(),
    memberId: state.value.currentMemberId,
    type: form.value.type,
    amount,
    category: form.value.category.trim() || '未分类',
    note: form.value.note.trim(),
    date: form.value.date
  })

  form.value.amount = ''
  form.value.category = ''
  form.value.note = ''
}

function removeRecord(id) {
  state.value.records = state.value.records.filter((r) => r.id !== id)
}

function exportBook() {
  const blob = new Blob([JSON.stringify(state.value, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  const stamp = new Date().toISOString().slice(0, 10)
  a.href = url
  a.download = `family-book-${stamp}.json`
  a.click()
  URL.revokeObjectURL(url)
}

function importBook(event) {
  const [file] = event.target.files || []
  if (!file) return
  const reader = new FileReader()
  reader.onload = () => {
    try {
      const data = JSON.parse(String(reader.result))
      if (!Array.isArray(data.members) || !Array.isArray(data.records)) throw new Error('格式错误')
      if (!data.currentMemberId && data.members[0]) data.currentMemberId = data.members[0].id
      state.value = data
      alert('导入成功')
    } catch {
      alert('导入失败：文件格式不正确')
    }
  }
  reader.readAsText(file)
  event.target.value = ''
}
</script>

<template>
  <main class="container">
    <h1>家庭记账本（Vue3 + 本地存储）</h1>

    <section class="card">
      <h2>家庭成员管理</h2>
      <div class="row">
        <input v-model="newMemberName" placeholder="输入成员姓名" @keyup.enter="addMember" />
        <button @click="addMember">添加成员</button>
      </div>
      <ul class="member-list">
        <li v-for="m in state.members" :key="m.id" :class="{ active: m.id === state.currentMemberId }">
          <button class="link" @click="state.currentMemberId = m.id">切换到 {{ m.name }}</button>
          <button class="danger" @click="removeMember(m.id)">删除</button>
        </li>
      </ul>
    </section>

    <section class="card">
      <h2>当前成员：{{ currentMember?.name || '未选择' }}</h2>
      <div class="summary">
        <p>收入：¥{{ summary.income.toFixed(2) }}</p>
        <p>支出：¥{{ summary.expense.toFixed(2) }}</p>
        <p>结余：¥{{ summary.balance.toFixed(2) }}</p>
      </div>
    </section>

    <section class="card">
      <h2>记账</h2>
      <div class="grid">
        <select v-model="form.type">
          <option value="expense">支出</option>
          <option value="income">收入</option>
        </select>
        <input v-model="form.amount" type="number" min="0" step="0.01" placeholder="金额" />
        <input v-model="form.category" placeholder="分类（如餐饮）" />
        <input v-model="form.date" type="date" />
      </div>
      <textarea v-model="form.note" placeholder="备注"></textarea>
      <button @click="submitRecord">保存账目</button>
    </section>

    <section class="card">
      <h2>账本导入导出</h2>
      <div class="row">
        <button @click="exportBook">导出为 JSON</button>
        <label class="upload">
          导入 JSON
          <input type="file" accept="application/json" @change="importBook" />
        </label>
      </div>
    </section>

    <section class="card">
      <h2>账目列表（{{ currentRecords.length }} 条）</h2>
      <table>
        <thead>
          <tr>
            <th>日期</th><th>类型</th><th>分类</th><th>金额</th><th>备注</th><th>操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="r in currentRecords" :key="r.id">
            <td>{{ r.date }}</td>
            <td>{{ r.type === 'income' ? '收入' : '支出' }}</td>
            <td>{{ r.category }}</td>
            <td :class="r.type">¥{{ r.amount.toFixed(2) }}</td>
            <td>{{ r.note || '-' }}</td>
            <td><button class="danger" @click="removeRecord(r.id)">删除</button></td>
          </tr>
        </tbody>
      </table>
    </section>
  </main>
</template>
