<template>
  <view class="calendar-panel">
    <view class="calendar v2-card">
      <view class="cal-head">
        <button class="nav-btn" aria-label="上个月" @click="shiftMonth(-1)">‹</button>
        <view class="cal-title">
          <text class="month-label">{{ viewYear }} 年 {{ viewMonth + 1 }} 月</text>
          <button v-if="!isCurrentMonth" class="back-today" @click="goToday">回到今天</button>
        </view>
        <button class="nav-btn" aria-label="下个月" @click="shiftMonth(1)">›</button>
      </view>
      <view class="week-row">
        <text v-for="day in WEEKDAYS" :key="day" class="week-cell">{{ day }}</text>
      </view>
      <view class="day-grid">
        <view
          v-for="cell in dayCells"
          :key="cell.key"
          class="day-cell"
          :class="{ 'is-other': !cell.inMonth, 'is-today': cell.isToday, 'is-selected': cell.dateKey === selectedKey, 'has-record': recordMap[cell.dateKey] }"
          @click="selectDay(cell)"
        >
          <text class="day-num">{{ cell.day }}</text>
          <view v-if="recordMap[cell.dateKey]" class="day-meta">
            <view class="dot" :class="{ rated: dayRating(cell.dateKey) }" />
            <text v-if="dayRating(cell.dateKey)" class="day-rating">{{ dayRating(cell.dateKey) }}★</text>
          </view>
        </view>
      </view>
    </view>

    <view class="day-detail">
      <text class="detail-label">{{ selectedLabel }}</text>
      <template v-if="selectedRecords.length">
        <view v-for="record in selectedRecords" :key="record.id" class="record v2-card">
          <text class="record-title">{{ record.title }}</text>
          <view class="stars" :class="{ saving: savingId === record.id }">
            <button
              v-for="value in 5"
              :key="value"
              class="star"
              :class="{ active: value <= (record.rating || 0) }"
              :disabled="savingId === record.id"
              @click="rate(record, value)"
            >★</button>
            <text class="stars-hint">{{ record.rating ? '再点一次当前星可取消' : '点星星补个评分' }}</text>
          </view>
          <text v-if="record.note" class="record-note">{{ record.note }}</text>
          <view class="record-items"><text v-for="item in record.items" :key="item.id">{{ item.name }}</text></view>
          <view v-if="record.images.length" class="record-images">
            <image v-for="(image, index) in record.images.slice(0, 3)" :key="index" :src="image.url || image" mode="aspectFill" />
          </view>
        </view>
      </template>
      <view v-else class="day-empty v2-card">
        <text class="day-empty-title">这一天还没有餐桌记忆</text>
        <text class="day-empty-copy">完成一次共同菜单后，它会出现在对应的日期里。</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { computed, ref } from 'vue'

const props = defineProps({ records: { type: Array, default: () => [] } })
const emit = defineEmits(['rate'])

const WEEKDAYS = ['一', '二', '三', '四', '五', '六', '日']

function dateKey(date) {
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  return `${y}-${m}-${d}`
}
function parseDate(value) {
  const date = value ? new Date(value) : null
  return date && !Number.isNaN(date.getTime()) ? date : null
}

const now = new Date()
const todayKey = dateKey(now)
const viewYear = ref(now.getFullYear())
const viewMonth = ref(now.getMonth())
const selectedKey = ref(todayKey)
const savingId = ref(null)

const isCurrentMonth = computed(() => viewYear.value === now.getFullYear() && viewMonth.value === now.getMonth())

const recordMap = computed(() => {
  const map = {}
  for (const record of props.records) {
    const date = parseDate(record.completed_at)
    if (!date) continue
    const key = dateKey(date)
    if (!map[key]) map[key] = []
    map[key].push(record)
  }
  return map
})

const dayCells = computed(() => {
  const first = new Date(viewYear.value, viewMonth.value, 1)
  const startOffset = (first.getDay() + 6) % 7 // 周一开头
  const start = new Date(viewYear.value, viewMonth.value, 1 - startOffset)
  const cells = []
  for (let i = 0; i < 42; i += 1) {
    const date = new Date(start.getFullYear(), start.getMonth(), start.getDate() + i)
    const key = dateKey(date)
    cells.push({
      key,
      dateKey: key,
      day: date.getDate(),
      inMonth: date.getMonth() === viewMonth.value,
      isToday: key === todayKey
    })
  }
  // 末行全部属于下个月时裁掉，避免日历过高
  return cells.slice(35).every((cell) => !cell.inMonth) ? cells.slice(0, 35) : cells
})

const selectedRecords = computed(() => recordMap.value[selectedKey.value] || [])
const selectedLabel = computed(() => {
  const [year, month, day] = selectedKey.value.split('-').map(Number)
  const base = `${month} 月 ${day} 日`
  return selectedKey.value === todayKey ? `${base} · 今天` : base
})

function dayRating(key) {
  const rated = (recordMap.value[key] || []).map((item) => item.rating).filter(Boolean)
  if (!rated.length) return 0
  return Math.round((rated.reduce((sum, value) => sum + value, 0) / rated.length) * 10) / 10
}

function selectDay(cell) { selectedKey.value = cell.dateKey }
function shiftMonth(step) {
  const date = new Date(viewYear.value, viewMonth.value + step, 1)
  viewYear.value = date.getFullYear()
  viewMonth.value = date.getMonth()
  selectedKey.value = dateKey(new Date(viewYear.value, viewMonth.value, 1))
}
function goToday() {
  viewYear.value = now.getFullYear()
  viewMonth.value = now.getMonth()
  selectedKey.value = todayKey
}

async function rate(record, value) {
  if (savingId.value) return
  const rating = value === record.rating ? null : value
  savingId.value = record.id
  try { emit('rate', record, rating) } finally { savingId.value = null }
}
defineExpose({ goToday })
</script>

<style scoped>
.calendar-panel{display:flex;flex-direction:column;gap:16px}
.calendar{padding:16px 14px 12px}
.cal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px}
.cal-title{display:flex;align-items:center;gap:8px}
.month-label{font-family:Georgia,'Songti SC',serif;font-size:16px;font-weight:700}
.back-today{margin:0;padding:2px 8px;background:rgba(127,155,120,.12);color:var(--color-secondary);font-size:10px;border-radius:10px;line-height:1.6}
.back-today::after{border:0}
.nav-btn{margin:0;width:30px;height:30px;padding:0;background:transparent;color:var(--color-primary);font-size:20px;line-height:28px;border-radius:50%}
.nav-btn::after{border:0}
.week-row{display:grid;grid-template-columns:repeat(7,1fr);margin-bottom:4px}
.week-cell{text-align:center;font-size:10px;color:var(--color-muted)}
.day-grid{display:grid;grid-template-columns:repeat(7,1fr)}
.day-cell{position:relative;display:flex;flex-direction:column;align-items:center;padding:6px 0 5px;border-radius:10px}
.day-num{font-size:12px;color:var(--color-text)}
.day-cell.is-other .day-num{color:color-mix(in srgb, var(--color-muted) 45%, transparent)}
.day-cell.is-today .day-num{color:var(--color-primary);font-weight:800}
.day-cell.is-selected{background:rgba(127,155,120,.16)}
.day-cell.is-selected .day-num{color:var(--color-secondary);font-weight:800}
.day-meta{display:flex;align-items:center;gap:2px;height:10px;margin-top:2px}
.dot{width:5px;height:5px;border-radius:50%;background:var(--color-secondary)}
.dot.rated{background:var(--color-accent)}
.day-rating{font-size:8px;color:var(--color-accent);transform:scale(.9)}
.detail-label{display:block;font-size:12px;font-weight:700;color:var(--color-primary);margin:2px 3px 10px}
.record{padding:16px;margin-bottom:12px}
.record-title{display:block;font-size:16px;font-weight:700}
.stars{display:flex;align-items:center;gap:4px;margin-top:8px}
.stars.saving{opacity:.5}
.star{margin:0;padding:0;width:30px;background:transparent;font-size:24px;line-height:30px;color:rgba(127,119,110,.28)}
.star::after{border:0}
.star.active{color:var(--color-accent)}
.stars-hint{font-size:9px;color:var(--color-muted);margin-left:4px}
.record-note{display:block;font-size:12px;color:var(--color-muted);line-height:1.6;margin-top:8px}
.record-items{display:flex;gap:7px;flex-wrap:wrap;margin-top:10px}
.record-items text{padding:5px 9px;border-radius:15px;background:rgba(127,155,120,.1);font-size:10px;color:var(--color-secondary)}
.record-images{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-top:12px}
.record-images image{width:100%;height:90px;border-radius:10px}
.day-empty{padding:22px;text-align:center}
.day-empty-title{display:block;font-size:13px;font-weight:700;color:var(--color-muted)}
.day-empty-copy{display:block;font-size:11px;color:var(--color-muted);margin-top:6px}
@media(min-width:720px){.calendar-panel{display:grid;grid-template-columns:1fr 1fr;gap:18px;align-items:start}}
</style>
